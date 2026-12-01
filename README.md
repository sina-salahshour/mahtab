# Mahtab

Mahtab is a backend framework written in Mah. Mount decorator-based controllers,
register context-based routes, and use the same declarations to generate an
OpenAPI document. Mahtab runs on Mahlanguage's `std:http` server and has no
package dependencies.

## Run the example

The Notes API stores its data in memory. Use the sibling Mahlanguage
checkout, which includes the public reflection accessors used to project
response DTOs. Run the following from `mahtab/`.

```sh
export PYTHONPATH="$PWD/../mahlang${PYTHONPATH:+:$PYTHONPATH}"
python3 -m mah run
```

Open [Swagger UI](http://127.0.0.1:3000/docs) or fetch the
[OpenAPI JSON](http://127.0.0.1:3000/openapi.json). The Swagger UI page loads
its assets from a CDN. Set `HOST` or `PORT` to change the listen address.

```sh
curl -X POST http://127.0.0.1:3000/notes \
  -H 'Content-Type: application/json' \
  -d '{"text":"Learn Mah"}'
curl http://127.0.0.1:3000/notes/1
python3 -m mah run -- --openapi > openapi.json
```

## Controllers and middleware

A controller is a decorated struct. Mount an instance and Mahtab discovers its
decorated instance methods. Register shared services with `provide` before
mounting the controller. An unbound, typed parameter receives the singleton of
that nominal type. Each app has its own registrations.

```mah
import mahtab from "./lib"
import http from "std:http"

struct Catalog { name: String }
struct Item { id: Number, catalog: String }

@mahtab.controller("/items", tags: ["catalog"])
struct Items {}

impl Items {
    ## Read a catalog item.
    @mahtab.get("/{id}", errors: [404])
    fn read(self, catalog: Catalog, @mahtab.path() @mahtab.minimum(1) id: Number) -> Item {
        if id > 10 { throw mahtab.error(404, "Item not found") }
        Item { id: id, catalog: catalog.name }
    }
}

let api = mahtab.app("Catalog API")
    .provide(Catalog { name: "Books" })
    .mount(Items {})
    .get("/health", fn(ctx) -> http.Reply { http.Reply.json(["ok": true]) })
    .use(fn(ctx, next) { next().set_header("X-Service", "catalog") })
    .docs()

api.serve(3000).wait()
```

Use `app.mount_handler(fn_name)` for a decorated top-level function. Use
`app.get(path, handler)` or `app.route(method, path, handler)` for direct
routes. Their handlers receive a `Context` with `request`, decoded `params`,
and a request-local `state` map. Import the type from `./context` alongside
`./lib` when you want to annotate callbacks. For an installed dependency,
import the library from `pkg:mahtab` and the type from
`pkg:mahtab/src/context`.

Middleware wraps downstream work in registration order. Return a reply to
short-circuit, or call `next()` and return its reply, optionally with changes.
Use `@mahtab.guard(check)` for access checks and `@mahtab.intercept(around)` to
wrap a controller or route. Guards receive a context and must return `true`.
Interceptors receive `(ctx, next)` like middleware. Controller decorators run
before route decorators. Handlers, middleware, guards, and interceptors
can await work and can return a Promise.

## Binding and validation

| Decorator | Source |
|---|---|
| `@mahtab.path()` | A `{parameter}` in the path template. |
| `@mahtab.query()` | The first query value for a name. |
| `@mahtab.header()` | The first header value for a case-insensitive name. |
| `@mahtab.body()` | A JSON body decoded into the declared Mah type. |
| `@mahtab.context()` | The request context. A typed `Context` also binds automatically. |
| `@mahtab.request()` | The underlying `http.Request`, also bound automatically by type. |

Path, query, and header decorators accept an optional name for binding a
differently named argument. Their supported types are `String`, `Number`,
`Bool` (`true` or `false`), and `Option` of those types. Unannotated text
bindings receive strings. Path values are required. Omitted query values,
headers, and bodies use the parameter default when written, or `none` for
`Option<T>`. JSON bodies accept `application/json` and `application/*+json`
media types. Typed JSON follows `std:json` decoding rules, including its
handling of extra fields and generic type parameters.

Use `min_length`, `max_length`, `minimum`, and `maximum` on arguments or DTO
fields. A `pipe(fn)` changes an already-bound argument or decoded field,
and `validate(fn)` checks the whole DTO after field hooks. Mah applies a
target's hooks closest to the declaration first, so place a pipe next to the
argument or field declaration to run it before validation.

## Replies and OpenAPI

A returned value is serialized to JSON. The default status is 201 for
POST and 200 for other methods. A declared `None` return defaults to 204.
Set `status:` on the route to choose another status, or return an
`http.Reply` for full control. Throw `mahtab.error(status, message)` for an
HTTP error. Invalid input returns 400, an unsupported body media type
returns 415, and unexpected errors return a generic 500. Use
`app.on_error(fn(error, ctx) { ... })` to customize unexpected-error handling.

Literal path segments take precedence over placeholders. A single trailing
slash is ignored. A known path responds to OPTIONS with the allowed methods,
and HEAD uses the GET handler when no explicit HEAD route exists. Requests
to unknown paths get 404, and unsupported methods on known paths get 405
with an `Allow` header.

`app.openapi()` returns an OpenAPI 3.1.1 document with reflected operation IDs,
Mah doc comments, path/query/header bindings, body and return types, and
reusable struct and enum schemas. It includes known validation constraints
and statuses declared through `errors: [404, ...]`. Write explicit annotations
when you want a detailed schema. A handler returning `http.Reply` supplies its
own wire response, so annotate the route status to document it. OpenAPI
reserves the Accept, Content-Type, and Authorization header names, which
Mahtab still supports at runtime. [OpenAPI 3.1.1 specification](https://spec.openapis.org/oas/v3.1.1.html)

## Request logs

Request logging is enabled by default. Each completed request prints its
method, target, status code and elapsed milliseconds. Disable it for an app
with `app.logging(false)`, or re-enable it with `app.logging()`.

## HTML templates

Configure a file directory with `app.views("views")`. Relative roots are
resolved from the process's working directory when the app is configured.
Use `@mahtab.render("catalog.html")` on a route returning a parameter map,
or return `mahtab.view("catalog.html", model)` to select the file dynamically.
Annotate dynamic HTML handlers with `templates.View` from
`pkg:mahtab/src/templates` so OpenAPI recognizes their media type. You can
supply `status:` to `view()` for a custom status or call
`app.render(name, model)` to get only the HTML string.

```html
{% include "partials/header.html" %}
<h1>{{ title }}</h1>
{% for book in books %}
  <p>{{ book.title }} {% if book.available %}Available{% else %}On loan{% endif %}</p>
{% else %}
  <p>No books found.</p>
{% endfor %}
{# Template comments are stripped. #}
```

Pass parameters as maps with identifiers as keys. Dot paths select nested
map values, loops accept vectors, and includes inherit the current scope.
Missing values interpolate as empty strings. Interpolation escapes HTML
text and quoted attribute values. Use validated values for URLs, and keep
JavaScript and CSS source in the template. Includes use literal `.html`
paths relative to the template root.

For standalone executables, use `app.view_sources(files)` with a map from
template names to their source strings. The demo generates this map from
its `views/` directory, so a deployed executable can render without
template files beside it.

## JSON response DTOs

```mah
struct Book {
    title: String,
    @mahtab.rename("shelfCode") shelf_code: String,
    @mahtab.hide() internal_note: String
}
```

Mahtab applies these decorators to automatically serialized JSON and to
`mahtab.json(value)`. Projection also applies to nested values inside
vectors, options, maps, and DTO fields. OpenAPI reflects the public names
and omits hidden fields from response schemas. Typed JSON request decoding
still uses the declared Mah field names. Returning a ready-made `http.Reply`
gives the handler control over its own body.

## Verify

```sh
python3 -m mah format --check
python3 -m mah check
python3 -m mah test
python3 -m mah build
```

The live HTTP test requires permission to listen on loopback. The in-process
suite exercises dispatch and documentation without sockets.
