# JumpServer PAM 客户端

[English](README.md) | **简体中文**

不再把密码写进代码或配置。应用在运行时从 [JumpServer](https://github.com/jumpserver/jumpserver)
PAM 获取凭据，密码轮换后自动切换，无需重启。

## 选择接入方式

| 我想… | 使用 | 文档 |
| --- | --- | --- |
| 在 Python 代码中取密 | Python SDK（3.9+） | [python](python/README.zh-hans.md) |
| 在 Go 代码中取密 | Go SDK（1.23+） | [go](go/README.zh-hans.md) |
| 在 Java 代码中取密 | Java SDK（11+） | [java](java/README.zh-hans.md) |
| 在 Node.js 代码中取密 | Node.js SDK（20.3+，含 TypeScript 类型） | [node](node/README.zh-hans.md) |
| 不改应用代码（凭据写入文件、EnvironmentFile 或模板，再重载服务） | PAM Agent（Linux、macOS、Windows，均支持 amd64 和 arm64） | [agent](agent/README.zh-hans.md) |
| 没有 SDK，通过本机 Socket 接入 | Unix Socket HTTP / WebSocket | [socket](socket/README.zh-hans.md) |
| 手动调试协议 | cURL 脚本 | [curl](curl/README.zh-hans.md) |

## 快速开始（Python）

1. 在 JumpServer 中创建**应用**，授权其可用账号，并在**接入向导**中下载身份配置（`jms_pam_config.py`）。
2. 执行接入向导提供的安装命令，从当前 JumpServer 的 `/static/pam/<版本号>/` 安装配套的 Python wheel 包。

3. 取密：

   ```python
   from jms_pam import Client
   from jms_pam_config import client_options, instance_id

   with Client(instance_id=instance_id, **client_options) as client:
       account = client.get_account(account_id="<account-id>")
       print(account.username)  # 密码在 account.secret
   ```

4. 处理轮换：继承 `Client`，实现 `on_account_changed`，然后调用 `watch_events()`。详见 [Python 文档](python/README.zh-hans.md)。

Go、Java、Node.js 的步骤相同，方法名按各自语言习惯命名。详见各语言文档。

## FAQ

**密码轮换时会发生什么？**
JumpServer 通过签名 WebSocket 推送事件。SDK 获取新凭据后调用你的 `on_account_changed`。
你在回调中新建连接并确认可用，把连接池切换过去，然后返回。回调返回后 SDK 才上报成功；
回调失败时 SDK 会重试。回调需要保证进程重启后重复执行也没有问题。

**JumpServer 不可用怎么办？**
SDK 总是先请求 API。遇到超时、网络错误或 HTTP 5xx 时，返回最近一次获取的凭据，并标记为本地值。
权限被拒绝或已撤销时，不再返回该凭据。

**能直接从 PyPI / Maven / npm 安装吗？**
`pip install jms-pam==1.0.2` 可以取密，但 1.0.2 不包含托管轮换回调。新接入请使用接入向导提供的
Python wheel 包或 SDK 源码包，确保 SDK 版本与当前 JumpServer 的文档一致。

**部署了多个副本，需要注意什么？**
每个副本需要各自稳定的实例 ID：在向导中分别生成身份文件，或为每个副本设置不同的 `JMS_INSTANCE_ID`。

**升级 JumpServer 会同时升级客户端吗？**
不会。SDK 和 PAM Agent 运行在你的主机上，需要单独升级。旧客户端继续使用原有接口。

**跨语言接口对照在哪？**
[EVENT_HANDLERS.md](EVENT_HANDLERS.md) 和各语言文档的“接口参考”章节。

**文档有哪些语言？**
每个客户端目录提供 10 种语言的 `README.<locale>.md`：`en`、`zh-hans`、`zh-hant`、`ja`、`ko`、`pt-br`、`ru`、`vi`、`es`、`fr`。

## 参与开发

```bash
go test -race ./go/... ./agent/...   # Go SDK + PAM Agent
python3 docs/build.py --check        # 检查生成的文档是否最新
```

发版流程、PyPI 发布与 JumpServer 集成见 [docs/maintainers.md](docs/maintainers.md)，文档生成见 [docs/README.md](docs/README.md)。

## 许可证

Copyright (c) 2014-2026 FIT2CLOUD, All rights reserved.

基于 [GNU General Public License v3](LICENSE) 许可，与 [JumpServer 主仓库](https://github.com/jumpserver/jumpserver)一致。
