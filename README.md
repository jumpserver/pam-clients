# JumpServer PAM Clients

**English** | [简体中文](README.zh-hans.md)

Stop hard-coding passwords. Your applications fetch credentials from
[JumpServer](https://github.com/jumpserver/jumpserver) PAM at runtime and pick up
password rotations automatically, without a restart.

## Pick an integration

| I want to… | Use | Guide |
| --- | --- | --- |
| Fetch credentials from Python code | Python SDK (3.9+) | [python](python/README.en.md) |
| Fetch credentials from Go code | Go SDK (1.23+) | [go](go/README.en.md) |
| Fetch credentials from Java code | Java SDK (11+) | [java](java/README.en.md) |
| Fetch credentials from Node.js code | Node.js SDK (20.3+, TypeScript types included) | [node](node/README.en.md) |
| Keep app code unchanged (credentials go to files, env files or templates, then the service reloads) | PAM Agent (Linux, macOS and Windows on amd64 and arm64) | [agent](agent/README.en.md) |
| Integrate without an SDK over a local socket | Unix Socket HTTP / WebSocket | [socket](socket/README.en.md) |
| Debug the protocol by hand | cURL scripts | [curl](curl/README.en.md) |

## Quick start (Python)

1. In JumpServer, create an **application**, authorize the accounts it may use, and
   download its identity config (`jms_pam_config.py`) from the **access wizard**.
2. Run the installation command from the wizard. It installs the Python wheel
   bundled with your JumpServer under `/static/pam/<version>/`.

3. Fetch a credential:

   ```python
   from jms_pam import Client
   from jms_pam_config import client_options, instance_id

   with Client(instance_id=instance_id, **client_options) as client:
       account = client.get_account(account_id="<account-id>")
       print(account.username)  # account.secret holds the password
   ```

4. To handle rotations, subclass `Client`, implement `on_account_changed`, and call
   `watch_events()`. See the [Python guide](python/README.en.md).

Go, Java and Node.js use the same steps and the same method names in their own style.
See each language guide.

## FAQ

**What happens when a password is rotated?**
JumpServer sends an event over a signed WebSocket. The SDK fetches the new credential
and calls your `on_account_changed` callback. Open a new connection, check that it
works, switch your pool to it, then return. The SDK reports success only after your
callback returns. If the callback fails, the SDK retries. Write your callback so it is
safe to run again after a restart.

**What if JumpServer is down?**
The SDK always tries the API first. On a timeout, network error or HTTP 5xx, it falls
back to the last credential it fetched and marks that value as local. If access is
denied or revoked, it stops returning the credential.

**Can I install from PyPI / Maven / npm?**
`pip install jms-pam==1.0.2` works for fetching credentials, but 1.0.2 does not include
managed rotation callbacks. For new integrations, use the Python wheel or SDK source
archive linked in the access wizard so the SDK matches your JumpServer documentation.

**I run several replicas. Anything special?**
Give each replica its own stable instance ID. Either generate separate identity files
in the wizard, or set a distinct `JMS_INSTANCE_ID` per replica.

**Does upgrading JumpServer upgrade the clients?**
No. SDKs and the PAM Agent run on your hosts, so upgrade them separately. Older clients
keep working with the APIs they already use.

**Where is the cross-language API reference?**
[EVENT_HANDLERS.md](EVENT_HANDLERS.md) (Chinese) and the "API reference" section of
each language guide.

**Which documentation languages are available?**
Each client directory has `README.<locale>.md` in 10 languages: `en`, `zh-hans`, `zh-hant`,
`ja`, `ko`, `pt-br`, `ru`, `vi`, `es`, `fr`.

## Contributing

```bash
go test -race ./go/... ./agent/...   # Go SDK + PAM Agent
python3 docs/build.py --check        # generated docs are up to date
```

Release process, PyPI publishing and JumpServer integration are covered in
[docs/maintainers.md](docs/maintainers.md). The doc generator is described in
[docs/README.md](docs/README.md).

## License

Copyright (c) 2014-2026 FIT2CLOUD, All rights reserved.

Licensed under the [GNU General Public License v3](LICENSE), the same license as the
[JumpServer](https://github.com/jumpserver/jumpserver) main repository.
