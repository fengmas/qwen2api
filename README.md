# qwen2API

把 Qwen 网页端的对话能力包装成本地 API 服务。一个 Go 进程同时充当反向代理、协议转换层和管理后台，对外暴露 OpenAI、Anthropic、Gemini 三套接口风格，对内维护一个 Qwen 账号池。

本仓库是技术研究用的分支版本，**不提供托管服务，不接受商业化使用**。

> [!WARNING]
> **仅限技术研究与交流，禁止任何形式的商业化使用。**
>
> 不得用于对外售卖、付费订阅、按量计费 API 转售或付费托管。本项目不附带任何上游服务的账号或授权，使用者须自行取得合法访问权限，并自行承担全部后果与法律责任。完整条款见 [LICENSE](./LICENSE)。

[English](./README_EN.md) | 简体中文

---

## 目录

- [它能做什么](#它能做什么)
- [运行要求](#运行要求)
- [部署](#部署)
- [第一次打开](#第一次打开)
- [接口一览](#接口一览)
- [调用示例](#调用示例)
- [环境变量](#环境变量)
- [数据与备份](#数据与备份)
- [源码构建](#源码构建)
- [排障](#排障)
- [授权与署名](#授权与署名)

---

## 它能做什么

| 能力 | 说明 |
| --- | --- |
| 多协议出口 | 同一份模型能力，可分别用 OpenAI、Anthropic、Gemini 三种格式调用 |
| 账号池 | 多个 Qwen 账号轮换，单账号并发受控，按对话/图片/视频分用途记录冷却 |
| 模型别名 | 传入 `gpt-4o`、`claude-sonnet-4-5`、`gemini-2.5-pro` 等名称会自动映射到上游实际模型，客户端无需改代码 |
| 本地管理台 | 浏览器里管理账号、下游密钥、运行参数，并可直接做对话、图片、视频测试 |
| 文件上下文 | 支持上传文件并把内容并入对话上下文，超长内容自动转为附件方式 |
| 运维探针 | `/healthz`、`/readyz`、`/keepalive` 三个端点，配合容器健康检查 |

后端是单个 Go 可执行文件，前端编译后作为静态资源嵌在同一个进程里，不需要额外跑 Nginx 或 Node。

## 运行要求

- Docker 20.10+ 与 Docker Compose v2，或
- 本地直接运行：Go 1.26+、Node.js 20+（仅构建前端时需要）
- 磁盘预留 3 GB 以上，浏览器运行时和上游缓存比较占空间
- 一个能正常访问 Qwen 网页端的网络出口

架构上容器同时需要 amd64 和 arm64 镜像，官方构建脚本已覆盖这两个平台。

## 部署

### 用 Docker Compose

```bash
git clone https://github.com/fengmas/qwen2api.git
cd qwen2api
cp .env.example .env
```

打开 `.env`，**至少**填好这一项：

```ini
ADMIN_KEY=换成一串足够长的随机字符串
```

然后启动：

```bash
docker compose up -d
docker compose logs -f qwen2api
```

看到健康检查通过即可。默认把 `7860` 端口映射到宿主机，想换端口改 `HOST_PORT`。

### 只用 docker run

```bash
docker run -d \
  --name qwen2api \
  --restart unless-stopped \
  -p 7860:7860 \
  -e ADMIN_KEY='你的管理密钥' \
  -v "$PWD/data:/app/data" \
  -v "$PWD/logs:/app/logs" \
  --shm-size 512m \
  yujunzhixue/qwen2api:latest
```

`--shm-size` 不能省。浏览器运行时在默认的 64 MB 共享内存下很容易崩，512 MB 是实测比较稳的下限。

### 放在反向代理后面

服务本身只监听明文 HTTP，TLS 交给外层处理。Nginx 需要补上这几行，否则流式输出会攒成一整块才吐出来：

```nginx
location / {
    proxy_pass http://127.0.0.1:7860;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_buffering off;
    proxy_read_timeout 1800s;
}
```

如果前面套了 Cloudflare，记得关掉它自己的缓冲，并把超时调到和上面一致。

## 第一次打开

访问 `http://服务器地址:7860`，会进入管理台。用 `.env` 里的 `ADMIN_KEY` 登录。

接着按顺序做三件事：

1. 在 **账号** 页添加至少一个 Qwen 账号。可以用账号密码，也可以直接粘 token。
2. 点一次 **校验**，确认账号状态变成可用。这一步会真正跑一遍上游登录流程。
3. 在 **密钥** 页创建一个下游 API Key。这个 Key 是给客户端用的，和管理密钥是两回事。

最后在 **对话测试** 页发一句话，能收到回复就说明整条链路通了。

> [!IMPORTANT]
> `ADMIN_KEY` 留空时管理接口是不设防的。只要这台机器能从公网访问，就必须设置，否则任何人都能进管理台并消耗你的账号。

## 接口一览

服务同时提供几套路径前缀，方便直接替换现有客户端里的 `base_url`：

| 协议 | 主要端点 |
| --- | --- |
| OpenAI 对话 | `POST /v1/chat/completions` |
| OpenAI Responses | `POST /v1/responses` |
| OpenAI 模型列表 | `GET /v1/models` |
| OpenAI 向量 | `POST /v1/embeddings` |
| OpenAI 图片 | `POST /v1/images/generations` |
| OpenAI 视频 | `POST /v1/videos/generations` |
| OpenAI 文件 | `POST /v1/files`、`DELETE /v1/files/{file_id}` |
| Anthropic | `POST /v1/messages`、`POST /v1/messages/count_tokens` |
| Gemini | `POST /v1beta/models/{model}:generateContent` |
| Gemini 流式 | `POST /v1beta/models/{model}:streamGenerateContent` |

不带 `/v1` 的短路径（如 `/chat/completions`）同样可用，给那些会自行拼接版本的客户端留了口子。

管理接口统一在 `/api/admin/` 下，需要 `ADMIN_KEY`。业务接口用下游 API Key，支持两种头部：

```http
Authorization: Bearer <下游 API Key>
```

```http
x-api-key: <下游 API Key>
```

## 调用示例

OpenAI SDK 只改两个地方：`base_url` 和 `api_key`。

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:7860/v1",
    api_key="在管理台创建的下游密钥",
)

resp = client.chat.completions.create(
    model="qwen3.7-plus",
    messages=[{"role": "user", "content": "用一句话解释什么是反向代理"}],
)
print(resp.choices[0].message.content)
```

流式只需要加一个参数：

```python
stream = client.chat.completions.create(
    model="qwen3.7-plus",
    messages=[{"role": "user", "content": "写一段 200 字的说明"}],
    stream=True,
)
for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="", flush=True)
```

直接发 HTTP 也可以：

```bash
curl http://127.0.0.1:7860/v1/chat/completions \
  -H "Authorization: Bearer $QWEN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3.7-plus",
    "messages": [{"role": "user", "content": "你好"}],
    "stream": false
  }'
```

换成 Anthropic 或 Gemini 客户端时，把 `base_url` 指向对应前缀即可，请求体不用改。

## 环境变量

完整清单见 [.env.example](./.env.example)，这里只列真正会影响行为的几组。

**必填**

| 变量 | 作用 |
| --- | --- |
| `ADMIN_KEY` | 管理台和管理接口的凭证 |

**常用调整**

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `HOST_PORT` | `7860` | 宿主机映射端口 |
| `MAX_INFLIGHT_PER_ACCOUNT` | `2` | 单账号同时处理的请求数，调高容易触发上游限流 |
| `BROWSER_POOL_SIZE` | `1` | 浏览器实例数量，每个实例约占几百 MB 内存 |
| `MAX_RETRIES` | `3` | 单次请求失败后的换号重试次数 |
| `UPSTREAM_STREAM_IDLE_TIMEOUT_SECONDS` | `180` | 上游多久没有新数据就判定超时 |
| `RATE_LIMIT_BASE_COOLDOWN` | `600` | 命中限流后的初始冷却秒数 |
| `LOG_LEVEL` | `INFO` | 改成 `DEBUG` 可看到更细的上游交互 |

账号和密钥也可以直接从环境变量注入，适合不方便挂载数据卷的场景：

```ini
QWEN_API_KEY=sk-给客户端用的密钥
QWEN_ACCOUNT_1=上游token;可选的邮箱;可选的密码
```

这类注入的账号和密钥只存在于进程内存里，不会写进 `data/` 下的文件，因此也无法在管理台删除。

## 数据与备份

所有状态都在挂载目录里，容器本身无状态，删掉重建不会丢数据。

```text
data/          账号、下游密钥、运行设置
logs/          运行日志
```

备份只需要打包 `data/`：

```bash
tar czf qwen2api-backup-$(date +%F).tar.gz data/
```

恢复时停容器、覆盖 `data/`、再启动即可。

> [!CAUTION]
> `data/` 里的文件是明文存储的，包含上游账号 token 和下游密钥。不要提交到 Git，不要上传到网盘，也不要贴进聊天窗口。`.gitignore` 已经排除了 `data/*.json`，但复制目录时仍需自己留心。

## 源码构建

单平台构建：

```bash
docker build -t qwen2api:local .
```

想在本地跑起来调试，需要两个终端：

```bash
# 终端一：前端开发服务器
cd frontend
npm install
npm run dev

# 终端二：后端
cd backend
go run .
```

或者用仓库里的 `start-all.go` 一次拉起两边：

```bash
go run start-all.go
```

改完代码跑一遍检查：

```bash
cd backend && go vet ./... && go test ./...
cd frontend && npm run typecheck && npm run build
```

## 排障

**管理台打不开或直接 401**

先确认 `.env` 里的 `ADMIN_KEY` 已填写，并且容器是用这个 `.env` 启动的。改完要 `docker compose up -d` 重建，`restart` 不会重新读环境变量。

**账号校验一直失败**

看 `logs/` 里对应时间段的记录。常见原因是上游要求验证、账号密码过期，或者服务器出口 IP 被上游风控盯上。换一个干净的出口网络能解决大部分情况。

**对话请求返回很快但没有内容**

说明上游返回了拦截页而不是正常数据，服务把它当成了空响应。检查日志里是否出现验证类关键字，这类问题出在上游侧，不在本服务。

**流式输出变成一次性返回**

反向代理开了缓冲。按前面 Nginx 那段把 `proxy_buffering` 关掉，并确认 Cloudflare 的缓冲也已关闭。

**容器反复重启**

多半是共享内存不够。确认启动参数带了 `--shm-size 512m`，或者 compose 里保留了 `shm_size: "512m"`。

**想看某个请求到底发了什么**

把 `LOG_LEVEL` 调成 `DEBUG` 再复现一次，日志里会有完整的上游请求路径和状态码。

## 授权与署名

### 非商业授权

本仓库以非商业条款发布，条款全文见 [LICENSE](./LICENSE)。概括来说：

- 允许阅读、学习、修改源码，也允许非营利的自托管使用。
- 允许在保留版权声明和本条款的前提下，非商业性地分发修改版本。
- 禁止售卖、付费订阅、按量计费转售、付费托管，以及任何以本项目为核心的收费产品。

需要商业授权请直接通过仓库的 Issue 联系维护者。

### 关于原作者

本项目并非从零开始。它的初始代码和整体设计来自 **YuJunZhiXue** 的 [qwen2API](https://github.com/YuJunZhiXue/qwen2API)，以及后续众多贡献者的提交。没有这些前期工作，就没有现在这个版本。

本仓库是在其基础上继续维护的分支，主要做了稳定性、协议兼容和部署体验方面的调整。原始版权归原作者及各位贡献者所有，具体贡献记录可以直接查看 Git 提交历史。

如果你要引用或二次分发，请同时保留对本项目和对上游原作者的署名。

### 免责声明

本项目按「现状」提供，不附带任何明示或默示担保。它不包含、也不授予任何上游服务的账号或访问权限。使用者需要自行确认所在地法律法规、上游服务条款与平台规则，并为自己的使用行为负责。作者与贡献者不对使用本项目产生的任何直接或间接损失承担责任。
