# Maintainer guide

Repository-internal notes: building, releasing, and how JumpServer consumes this repo.
End users should start from the [root README](../README.md).

## Layout

- `python/`, `go/`, `java/`, `node/`: SDKs. They speak one HTTP / WebSocket protocol (version 1),
  and Python is the feature reference. Client versions are independent of JumpServer versions.
- `agent/`: standalone Go module. The entry point is `agent/cmd/pam-agent`, the implementation is in
  `agent/internal/agent`, and it reuses the Go SDK through a local replace. See
  [agent-development.md](agent-development.md).
- `go.work` selects the Go version for workspace builds, CI and releases. The Go SDK
  keeps Go 1.23 as its minimum version for downstream applications.
- Naming follows each language's conventions: Python PEP 8 (`snake_case`, keyword args, dataclasses,
  context manager), Go Effective Go (`context.Context`, explicit errors), Java `lowerCamelCase`,
  Node.js `camelCase` + Promise.

## Build and test

```bash
go test -race ./go/... ./agent/...
(cd agent && go build -trimpath -o pam-agent ./cmd/pam-agent)
python3 docs/build.py --check
```

## Release

1. Update `python/jms_pam/_version.py`, the Go, Java and Node.js versions checked by
   `distribution.py`, and the SDK version in `agent/go.mod`. Regenerate the guides with
   `python3 docs/build.py` and update the client version in `tests/contract-server.js`.
2. Push tag `vX.Y.Z`. Release CI checks the tag, tests the Agent and runs
   `python3 distribution.py --output dist` to build the draft release assets.
3. For Go module proxy distribution, also push `go/vX.Y.Z`.
4. Once release CI and the SDK contracts CI pass, publish the draft.

For a local build, install `build`, `setuptools` and `wheel` and run the same command
with a fresh output directory. `dist/<version>/` contains the Agent for Linux, macOS
and Windows on amd64 and arm64, source archives, Python packages, `manifest.json`
and `SHA256SUMS`. Use `--platforms linux/amd64,linux/arm64` for a Linux-only build.

### PyPI (`jms-pam`)

`.github/workflows/publish-python.yml` runs when a GitHub Release is published. It builds the wheel
and sdist, checks that the version matches the tag, and uploads through PyPI Trusted Publishing.
No secrets are needed. To retry, re-run the workflow manually with an existing tag.

One-time setup: on PyPI, add a GitHub Trusted Publisher to `jms-pam` under the `jumpserver` org with
owner `jumpserver`, repo `pam-clients`, workflow `publish-python.yml` and environment `pypi`. Then
create a GitHub environment with the same name, `pypi`.

## JumpServer integration

JumpServer pins this repo as a submodule at `apps/accounts/clients`:

```bash
git submodule update --init --recursive apps/accounts/clients
```

To update it, check out the target commit in the submodule, then commit the new gitlink in
JumpServer. Core runs `distribution.py` during its image build and copies the versioned
downloads to `apps/static/pam/`. At startup, `collectstatic` places them in
`data/static/pam/`. Web serves this shared directory at `/static/pam/<version>/`.
When SDK capabilities change, also update `credential_client/documentation.py` in Core.
