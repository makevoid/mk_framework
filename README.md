<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/readme-banner-dark-1280x320.png">
    <img src=".github/assets/readme-banner-light-1280x320.png" alt="MK Framework" width="100%">
  </picture>
</p>
<p align="center"><b>Small, fast Ruby JSON APIs on Roda + Sequel</b></p>

# MK Framework

A small Ruby framework for JSON APIs, built on [Roda](https://roda.jeremyevans.net/)
with optional [Sequel](https://sequel.jeremyevans.net/) database support.

Each action has a controller that prepares data and a handler that formats the
response. MK handles routing, JSON, input helpers, and persistence for standard
CRUD actions. Queries, validation, authorization, and transactions stay in your app.

## Create an app

The framework requires Ruby 3.2+ and Bundler. Install the gem and generate a blog API:

```sh
gem install mk_framework -v 0.2.5
mk_frame_init --cli 'app_name:blog, model_name:post, fields:[title:string, description:text]'
cd blog
bundle install
bundle exec rake db:migrate
bundle exec rake dev
```

The API runs at `http://127.0.0.1:3000`. Set `HOST` or `PORT` to change the bind address.
Try creating a post:

```sh
curl -X POST http://127.0.0.1:3000/posts \
  -H 'Content-Type: application/json' \
  -d '{"title":"Hello", "description":"My first post"}'
```

Run `mk_frame_init` without arguments for interactive prompts, or
`mk_frame_init --help` for options. The destination must not already exist.
Supported field types are `string`, `text`, `integer`, `float`, `boolean`, `date`,
and `datetime`. Generated fields are required; IDs and timestamps are automatic.

The generated app includes SQLite, migrations, request specs, and one controller
and handler per action:

```text
app.rb
config.ru
database.rb
db/migrations/001_initial.rb
models/post.rb
routes/posts/controllers/{index,show,create,update,delete}.rb
routes/posts/handlers/{index,show,create,update,delete}.rb
spec/request/posts_spec.rb
```

Use `bundle exec rake routes` to inspect endpoints and `bundle exec rspec` to run
tests. Migrations run explicitly, never on server boot. `DATABASE_URL` overrides
the local SQLite database; tests use a private in-memory database.

For an existing app, add `gem 'mk_framework', '~> 0.2.5'` to its Gemfile.
`require 'mk_framework'` loads the core; `require 'mk_framework/sequel'` enables
persistence and requires the app to install `sequel` and a database driver.

## Try a sample app

The [sample apps](https://github.com/makevoid/mk_framework_sample_apps) contain
33 Ruby APIs paired with MkFrame JavaScript frontends. They use the published
`mk_framework` gem and `mkframe` npm package.

To run Fieldnotes, the blog with nested comments, install Ruby 3.3+, Bundler,
Node 20.19+ or 22.12+, and npm, then:

```sh
git clone https://github.com/makevoid/mk_framework_sample_apps.git
cd mk_framework_sample_apps
bundle install
cd sample_app04
bundle exec rake setup
bundle exec rake dev
```

Open `http://127.0.0.1:5184/`; the API runs on `http://127.0.0.1:9404`.
`setup` installs dependencies, migrates, and seeds demo data. Later starts only
need `bundle exec rake dev`. Run `bundle exec rake spec` for this app's API tests.

A few useful starting points:

| Sample | What to read it for |
| --- | --- |
| [01 · Daybook](https://github.com/makevoid/mk_framework_sample_apps/tree/main/sample_app01/api) | CRUD controllers, permitted input, pagination, and response fields |
| [04 · Fieldnotes](https://github.com/makevoid/mk_framework_sample_apps/tree/main/sample_app04/api) | Nested comments, parent scoping, and eager-loaded associations |
| [06 · Elsewhere](https://github.com/makevoid/mk_framework_sample_apps/tree/main/sample_app06/api) | External HTTP calls, deadlines, and explicit cache writes |
| [24 · Digsite](https://github.com/makevoid/mk_framework_sample_apps/tree/main/sample_app24/api) | Transactions, version checks, and retained history |

Each sample's `Readme.md` covers setup; `api/README.md` describes its endpoints
and data rules. Response shapes belong to each app: some handlers return arrays,
others return envelopes such as `{ post: ... }` or `{ records: ..., total: ... }`.

## How an action works

With Sequel enabled, a create controller returns a new record. MK saves it and
passes its raw values to the handler. These classes live in separate action files,
inside the application's namespace:

```ruby
# routes/posts/controllers/create.rb
module Blog
  class PostsCreateController < MK::Controller
    route do |r|
      Post.new(r.input.permit(title: String, description: String))
    end
  end
end

# routes/posts/handlers/create.rb
module Blog
  class PostsCreateHandler < MK::Handler
    handler do |r|
      r.response.status = 201
      { post: model.slice(:id, :title, :description) }
    end
  end
end
```

`model` is the handler's prepared data, not a Sequel model. Handlers select public
fields and return a Hash or Array; MK serializes it to JSON. The samples often
share a model-defined `public_attributes_list` instead of repeating field names.
Keep database queries in controllers or the application services they call.

| Registered action | Controller returns | MK does before the handler |
| --- | --- | --- |
| `create` | `Post.new(attributes)` | Saves, then converts to raw values |
| `update` | An existing record after `record.set(attributes)` | Saves, then converts to raw values |
| `delete` | The record to delete | Destroys with hooks, then converts to raw values |
| `show` | A record | Converts to raw values |
| `index` | A dataset or array | Materializes and converts to raw values |

Returning `nil` produces 404. Nested records and datasets are converted too, but
are not automatically saved or deleted. Select associations in the controller;
MK does not load them implicitly.

For multi-record writes, use an explicit transaction and return raw hashes or
arrays after saving. This avoids a second automatic write. Custom action names
do not automatically save or destroy records. Sample 24 demonstrates this pattern.

## Routes and request helpers

The generated `app.rb` loads the database and models, declares resources, then
calls `App.boot!`. Inside its `MK::Application` subclass:

```ruby
configure root: ROOT, namespace: Blog, legacy_post_routes: false

resource_routes do
  resources :posts do
    resources :comments
  end
end
```

`resources :posts` maps to `PostsIndexController` / `PostsIndexHandler` and the
corresponding show, create, update, and delete classes:

| Method | Path | Action |
| --- | --- | --- |
| GET / HEAD | `/posts` | index |
| POST | `/posts` | create |
| GET / HEAD | `/posts/:id` | show |
| PATCH / PUT | `/posts/:id` | update |
| DELETE | `/posts/:id` | delete |

PATCH and PUT share the same action; generated controllers preserve omitted
fields. The samples also enable legacy `POST /posts/:id` and
`POST /posts/:id/delete` aliases. New generated apps disable them with
`legacy_post_routes: false`.

Controllers receive the Roda request as `r`:

```ruby
r.path_params.fetch(:id)                  # URL identifier, always a string
r.input.permit(title: String)             # Allowed, supplied fields only
r.input.require(:query)                   # Required string
r.input.integer(:quantity, default: 1, min: 1, max: 20)
r.page                                   # { limit: 25, offset: 0 } by default
```

`permit` returns symbol keys, ignores unknown fields, and rejects wrong types
with 400. It does not require fields to be present; model validation handles
missing or invalid domain values. Use `[String, NilClass]` to allow null and
`:boolean` for booleans. `r.input` keeps body/query fields separate from URL IDs.

Apply pagination to an ordered query in an index controller:

```ruby
route do |r|
  page = r.page
  Post.order(:id).limit(page[:limit], page[:offset])
end
```

Defaults allow limits of 1–100 and offsets of 0–10,000. Configure `page_size`,
`max_page_size`, and `max_offset` before boot to change them.

Nested routes expose parent IDs, such as `r.path_params[:post_id]`. Look up the
child through the permitted parent in the controller; nesting does not load or
authorize records. Comment files still live under `routes/comments/`.
See [routing](docs/routing.md) for scoping, authentication hooks, custom actions,
and native Roda routes. Restart the server after code changes; boot freezes the app.

## Errors and deployment

Raise MK errors for intentional failures, for example `MK::BadRequest` (400),
`MK::Unauthorized` (401), `MK::Forbidden` (403), or `MK::NotFound` (404).
Automatic persistence maps model validation failures to 422 and expected
constraint/hook conflicts to 409. Use `r.halt(status, body)` for an explicit response.

JSON request bodies must be objects and are limited to 1 MiB by default
(`max_body_bytes`). Unexpected errors return a sanitized 500 response with a
request ID, also sent in `X-Request-ID` and the error log. Production is the
default; set `RACK_ENV=development` to include debug details.

See [deployment](docs/deployment.md) for database connections, authentication,
logging, and release checks. To work on the framework itself:

```sh
bundle install
bundle exec rake          # Framework specs
bundle exec rake build    # Build the gem in pkg/
```
