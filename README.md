# UEditorPlus × 秀米图文接入示例

一个最小可运行的 Demo：把[秀米图文编辑器](https://xiumi.us)接入 [UEditorPlus](https://github.com/ueditor-plus/UEditorPlus) 富文本编辑器。点击工具栏的「秀米」按钮即可弹窗打开秀米画布，排版完成后一键同步回编辑器，远程图片 / 视频 / 背景图自动转存到自有服务器。

## 功能特性

- 工具栏一键打开「秀米图文消息助手」
- 粘贴时自动转存远程资源：`img` / `video` / `source` / `background-image` / SVG `image` / `data-background`
- 同一资源去重上传，避免重复请求
- 自动移除 `script` 及 `on*` 事件属性，降低 XSS 风险
- 上传接口与 Token 全部运行时配置，**源码中不硬编码任何敏感信息**

## 目录结构

```
.
├── index.html                 # 演示入口：编辑器初始化、资源转存、配置注入
└── UEditorPlus/               # UEditorPlus 编辑器及秀米适配插件
    └── xiumi/
        ├── xiumi-ue-dialog-v5.js   # 注册「秀米」工具栏按钮
        ├── xiumi-ue-dialog-v5.html # 秀米 iframe 容器与 postMessage 桥接
        └── xiumi-ue-v5.css
```

## 快速开始

### 1. 启动静态服务

需从**仓库根目录**通过 HTTP 打开（弹窗 iframe 路径相对根目录，不支持 `file://` 直接打开）：

```bash
npx serve .          # 或 python3 -m http.server 8080
```

### 2. 注入配置

在地址栏追加参数访问：

```
http://localhost:3000/index.html?api=https://your-domain.com&token=YOUR_TOKEN
```

| 参数 | 说明 |
| --- | --- |
| `api` | 后端服务根地址，如 `https://your-domain.com`（不要带结尾 `/`） |
| `token` | 接口鉴权 Bearer Token |

配置会缓存到浏览器 `localStorage`（key：`xiumi-demo-config`），后续打开无需重复填写。清除方式：

```js
localStorage.removeItem("xiumi-demo-config");
```

### 3. 后端接口约定

| 接口 | 方法 | 请求 | 返回 |
| --- | --- | --- | --- |
| `/common/file/upload` | POST | `multipart/form-data`，字段 `file`，附加 `module=circle`，Header `Authorization: Bearer <token>` | `{ "url": "https://..." }` |
| `/common/ueditor/url/upload` | POST | JSON `{ "url": "https://..." }` | `{ "url": "https://..." }` 或 `{ "data": { "url": "..." } }` |

## 工作原理

1. `UE.registerUI('xiumi', ...)` 注册工具栏按钮，弹出 Dialog 并加载 `https://xiumi.us/studio/v5#/paper`
2. iframe 加载完成后向秀米发送 `XIUMI:3rdEditor:Connect` 建立连接
3. 监听 `message` 事件，收到秀米返回的 HTML 后触发编辑器的 `xiumiPaste` 事件
4. `processXiumiHtml()` 使用 `DOMParser` 解析 HTML，遍历并替换所有远程资源地址
5. `cleanXiumiHtml()` 清理危险属性，最后通过 `insertHtml` 写入编辑器

## 安全提示

- 请勿在源码中硬编码 Token 或内网地址。
- 若仓库历史中曾提交过真实 Token，请**立即在服务端撤销并轮换**——删除代码不会清除 Git 历史中的敏感信息。
- 资源转存接口应对传入 URL 做协议 / 域名校验，防范 SSRF。

## 常见问题

**Q：点击「秀米」按钮没反应？**
A：确认从仓库根目录通过 HTTP 服务访问（非 `file://`），且 `UEditorPlus/xiumi/` 目录可正常访问。

**Q：上传失败？**
A：检查 `api` / `token` 是否已配置，打开浏览器控制台查看具体错误，并确认后端响应体中包含 `url` 字段。
