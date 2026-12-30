<p align="center">
  <a href="https://kurkik.pavelon.dev/review/">
    <img src="docs/og-review.png" alt="Kurkik Review: catch API drift before your consumers do" width="838px" height="440px">
  </a>
</p>

`kurkikr` reads a project's messaging code and tells you, without an IDE, broker or build:

- **APIs**: which channels the code receives from and sends to, per protocol, with payloads.
- **Topology**: who produces and who consumes each channel, replies, forwards, and call chains from a listener to a send.
- **Cross-protocol forwarding**: a message that comes in on one protocol and goes out on another.
- **Inspections**: mistakes that make the framework refuse to start or silently lose messages, with severity, file and
  line.
- **Pull requests**: which APIs a change adds, removes or changes, and which findings it introduces.

| | |
|---|---|
| Spring (Java and Kotlin) | Kafka, RabbitMQ (AMQP), JMS, Pulsar, Amazon SQS, Amazon SNS, STOMP |
| FastStream (Python) | Kafka, RabbitMQ, MQTT, NATS (JetStream, KV, object store), Redis (pub/sub, list, stream) |

This repository holds the releases, the GitHub Action and the documentation.

## Install

macOS (Apple silicon and Intel) and Linux (x86_64 and arm64):

```bash
curl -fsSL https://raw.githubusercontent.com/kurkik/kurkik-review/master/install.sh | sh
```

It installs into `~/.kurkikr`. It takes the newest stable release, or the newest pre-release while there is no stable
one; `sh -s -- --version=1.0.0-eap.1` installs a given version.

On Windows, unpack the zip from [Releases](https://github.com/kurkik/kurkik-review/releases) and put `bin\kurkikr.exe`
on the `PATH`.

Every file of a release is signed with the release key `98E2 4FB7 BBFF 7ED2 58D5  EAF1 BFA6 A9C8 FBE4 5EDA`
([kurkikr-release.asc](kurkikr-release.asc)). The installer checks the checksum, and the signature when `gpg` is
installed.

## License

Kurkik Review is paid software, used with a license key: a Kurkik Review key (`KURKIK-REVIEW-…`) or an All Products Pack
key (`KURKIK-ALL-…`). [Buy one, or start the 14-day trial](https://buy.polar.sh/polar_cl_3Vb9TpnUbpRkl22SIQ18TrdDJP5ovgSgxy2RR0HNnWr).
A key works with every release while it is valid.

```bash
kurkikr license set KURKIK-REVIEW-…   # stored in the OS keychain
kurkikr license status
```

A lease taken with the key is checked locally and works offline for up to 15 days. For machines and CI runners that
cannot reach the license server, get an offline key at [license.pavelon.dev](https://license.pavelon.dev/).

| Variable | What |
|---|---|
| `KURKIK_REVIEW_LICENSE_KEY`, `KURKIK_LICENSE_KEY` | A license key |
| `KURKIK_REVIEW_LICENSE_LEASE`, `KURKIK_LICENSE_LEASE` | An offline key: no network at all |
| `KURKIK_REVIEW_LICENSE_LEASE_FILE`, `KURKIK_LICENSE_LEASE_FILE` | A file holding an offline key |

Without a valid license every command except `license`, `--help` and `--version` exits with **77**.

The terms are in [LICENSE.md](LICENSE.md): the software is proprietary and provided "as is".

## Use

```bash
cd my-service
kurkikr                          # a summary, and the reports written to .kurkik-review/
kurkikr apis                     # every channel per protocol
kurkikr topology                 # producers and consumers, then every flow
kurkikr inspect                  # every finding
kurkikr diff --base origin/main  # what a change adds, removes or changes
kurkikr mcp                      # the same for AI agents, over MCP
```

### Claude Code plugin

The plugin adds the Kurkik Review skill and MCP server to Claude Code. It runs the `kurkikr` command on your `PATH`, so
[install Kurkik Review](#install) first and [set your license key](#license). Then, inside Claude Code:

```text
/plugin marketplace add kurkik/kurkik-review
/plugin install kurkikr@kurkik-review
```

Restart Claude Code, or run `/reload-plugins`. If you added the MCP server by hand before, remove it with
`claude mcp remove kurkikr`, so it is not set up twice.

On GitHub, on every pull request:

```yaml
permissions:
  contents: read
  pull-requests: write
jobs:
  kurkik-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: kurkik/kurkik-review@master   # or a release tag, such as v1.0.0-eap.1
        with:
          license-key: ${{ secrets.KURKIK_REVIEW_LICENSE_KEY }}
```

Or as a reusable workflow, which also sends the findings to
[code scanning](docs/github-action.md#code-scanning) ([how to turn it on](docs/github-action.md#turn-it-on)):

```yaml
on:
  pull_request:
  push:
    branches: [main]
jobs:
  kurkik-review:
    permissions:
      contents: read
      pull-requests: write
      security-events: write
      actions: read   # private repositories
    uses: kurkik/kurkik-review/.github/workflows/review.yml@master   # or a release tag
    secrets:
      license-key: ${{ secrets.KURKIK_REVIEW_LICENSE_KEY }}
```

## Documentation

- [The GitHub Action and `kurkikr diff`](docs/github-action.md)
- [MCP for AI agents](docs/mcp.md), and the [agent skill](skills/kurkikr/SKILL.md)
- [Every inspection](docs/inspections.md)
- [Changelog](CHANGELOG.md)

## Known limits

- **Kotlin**: some constructs are read wrong. A file with a syntax error is still read declaration by declaration, and
  the file is named in a note. Import aliases are not followed.
- **No type resolution across libraries**: a send is recognised by its receiver's declared type, so a template reached
  through an untyped factory or a `var` is missed.
- **Several services in one repository** (each with its own configuration): a scan of the whole repository does not keep
  them apart. A `${...}` placeholder, or a constant in a class that every service has, takes one service's value, and
  classes of the same name are not told apart, so some flows are reported that do not exist. Scanning one service at a
  time (`-p services/<name>`) gets the names right, but leaves shared libraries out.
- **Call chains**: up to 5 hops. A hop through an interface is marked *inferred*.
- **FastStream**: brokers and routers must be module-level assignments, and class-based handlers are not read.
- **FastStream, duplicate Kafka group id**: reported for Spring only.
- **FastStream, a broker or router that nothing starts**: not reported when another variable or function has the same
  name.
- **FastStream NATS, pull without a stream**: reported for `pull_sub=True`, not for a `PullSub(...)` object.

Report problems in this repository's issues.
