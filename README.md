# Vectrune Health

[How to use](https://davethomas11.github.io/vectrune-health/) · [Rune-Web source](docs/usage.rune)

A small Rune package that adds `GET /health` to a REST app. It returns HTTP
200 with the plain-text body `OK` when the route is reachable. This is a
**liveness check**, not a readiness check: it does not verify a database or
other dependencies.

## Install

The Git dependency manager is experimental and requires a Vectrune source
build that includes `vectrune deps`.

```sh
vectrune deps add https://github.com/davethomas11/vectrune-health.git --name health --tag v0.1.0
vectrune deps install
```

In your app:

```rune
#!RUNE
import "pkg:health/health.rune"

@App
name = My API
type = REST
port = 3000
```

Start the app with `vectrune app.rune`, then run:

```sh
curl -i http://127.0.0.1:3000/health
```

Commit `vectrune.toml` and `vectrune.lock` with your app. Use `vectrune deps
install --locked` to restore the locked revision in CI. Rune package sections
are merged, not namespaced: this package defines `@Route/GET /health`, so avoid
defining a conflicting route unless you intend to override it.

## Development

```sh
vectrune fmt . --check
vectrune test tests --type native
```

License: [MIT](LICENSE).
