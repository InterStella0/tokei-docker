# Self-hosted tokei badge service

A Docker stack that runs [`tokei_rs`](https://github.com/XAMPPRocky/tokei_rs) — the web service
behind the old `tokei.rs` badges. It clones a repository on demand and returns an SVG
lines-of-code badge you can embed in any README.

## Public instance

There's a hosted instance running at **`https://tokei.queeniemella.cc`** — you're welcome to use it
directly without deploying anything. Just point a badge at it:

```markdown
![lines of code](https://tokei.queeniemella.cc/b1/github/<user>/<repo>?category=code)
```

See [Badge URL format](#badge-url-format) for all the options. If you'd rather run your own, follow
the deploy steps below.

## Deploy

With Compose:

```sh
docker compose up -d
```

OR

```sh
HOST_PORT=YOUR_PORT docker compose up -d
```

The service listens on **port 8000** (`http://localhost:8000`).

## Smoke test

```sh
curl "http://localhost:8000/b1/github/XAMPPRocky/tokei?category=code"
```

You should get an `<svg ...>` document back. Open the same URL in a browser to see the rendered
badge. The **first** request for a repo is slow (it clones the repo); later requests are cached.

## Badge URL format

```
https://tokei.queeniemella.cc/b1/<host>/<namespace>/<repo>?<params>
```

Example (the repo from your reference link):

```
https://tokei.queeniemella.cc/b1/github/InterStella0/gfl-ze-watcher?style=flat&category=code&type=JavaScript
```

Markdown snippet for your README:

```markdown
![lines of code](https://tokei.queeniemella.cc/b1/github/<user>/<repo>?category=code)
```

### Query parameters

| Param      | Values                                                        | Default |
|------------|---------------------------------------------------------------|---------|
| `category` | `code`, `blanks`, `files`, `lines`, `comments`                | `lines` |
| `type`     | comma-separated languages, e.g. `JavaScript,Rust`             | all     |
| `style`    | `flat`, `flat-square`, `plastic`, `for-the-badge`, `social`   | `flat`  |
| `branch`   | branch name                                                   | `HEAD`  |
| `label`    | custom left-side text                                         | —       |
| `color`    | hex (`#007ec6`) or CSS color name                             | blue    |
| `logo`     | URL to an SVG icon                                            | —       |
