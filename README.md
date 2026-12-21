# Sub-Store自用脚本仓库

收录 Sub-Store 自用脚本，用于生成 sing-box 配置、转换规则集和批量重命名订阅节点。

## sing-box 配置模板

根据客户端的 sing-box 内核版本选择模板，再按[订阅注入脚本的使用方法](#订阅注入脚本-sub-store-configjs)生成完整配置。

**sing-box 1.14.x**

```text
https://raw.githubusercontent.com/inkzer0/substore-script-shelf/main/singbox-config-1.14.json
```

**sing-box 1.15.0-beta.4**

```text
https://raw.githubusercontent.com/inkzer0/substore-script-shelf/main/singbox-config-1.15-beta4.json
```

### 版本差异

| 配置项 | 1.14.x | 1.15.0-beta.4 |
|---|---|---|
| TUN 协议栈 | `mixed` | sing-tun 原生协议栈 |
| DNS 竞速失败处理 | 显式返回 `SERVFAIL` | 使用默认 DNS 服务器 |
| `route_only` | 不支持 | 已启用，解析结果仅用于分流，支持域名的代理仍接收原始域名 |

### 策略组说明

`Proxy`、`Global` 和 `Game` 可以独立选择节点。

| 策略组 | 用途 | 默认选择 |
|---|---|---|
| `Proxy` | 常规代理及未匹配流量 | 第一个订阅节点 |
| `Global` | AI、Google、微软、社交媒体等 | `Proxy` |
| `Game` | 游戏及游戏平台下载 | `Proxy` |
| `DIRECT` | 直连 | — |

## 订阅注入脚本

`sub-store-config.js` 默认把订阅中的节点和端点添加到模板已有的所有 `selector` 和 `urltest` 策略组，保留各组原有选项。你可以使用自己的 sing-box JSON 模板，也可以使用本仓库提供的两份模板。

### 使用方法

1. 在 Sub-Store 的「文件管理」中选择自己的模板文件。使用本仓库模板时，新建文件，内容选择「远程」，填入上方对应版本的模板链接。

2. 在「脚本操作」中选择「远程链接」，填入以下地址。

   ```text
   https://raw.githubusercontent.com/inkzer0/substore-script-shelf/main/sub-store-config.js
   ```

3. 打开参数编辑器，根据订阅来源选择一种填写方式。

   | 订阅来源 | 参数 | 示例 |
   |---|---|---|
   | 已有订阅 | `name` | `name=机场名称` |
   | 组合订阅 | `type`、`name` | `type=组合订阅&name=组合名称` |
   | 远程订阅 | `url` | `url=https://example.com/sub` |

4. 保存文件，复制 Sub-Store 生成的文件链接，导入 sing-box 客户端。

此脚本改自 [xream/scripts 的 sing-box 模板脚本](https://github.com/xream/scripts/blob/main/surge/modules/sub-store-scripts/sing-box/template.js)。

## 转换规则集

[sub-store-file.js](https://github.com/inkzer0/substore-script-shelf/blob/main/sub-store-file.js) 用于将同一份规则列表实时转换为不同客户端所需的规则集格式。

只需维护一份源文件，各客户端通过 `target` 参数获取对应格式的规则集。修改源文件后，各客户端下次更新规则集时即可同步生效。

### 支持的格式

| 客户端 | 请求参数 | 输出格式 |
|---|---|---|
| sing-box | `?target=singbox` | JSON（source） |
| Mihomo / Clash | `?target=clash` | YAML（classical） |
| Quantumult X | `?target=qx` | QX 规则 |
| Surge | `?target=surge` | Surge 规则 |
| Loon / Shadowrocket 等 | `?target=text` | 通用纯文本 |

### 使用方法

1. 在 Sub-Store 的「文件管理」中新建普通文件，填入规则，每行一条。

   ```text
   DOMAIN,example.com
   DOMAIN-SUFFIX,google.com
   DOMAIN-KEYWORD,youtube
   IP-CIDR,192.168.0.0/16,no-resolve
   ```

2. 在「脚本操作」中选择「远程链接」，填入以下地址，无需额外参数。

   ```text
   https://raw.githubusercontent.com/inkzer0/substore-script-shelf/main/sub-store-file.js
   ```

3. 保存文件，复制 Sub-Store 生成的文件链接，在链接末尾添加对应的 `target` 参数。

### 链接示例

假设生成的文件链接为：

```text
https://example.com/api/file/MyRule
```

**sing-box**

```text
https://example.com/api/file/MyRule?target=singbox
```

**Mihomo / Clash**

```text
https://example.com/api/file/MyRule?target=clash
```

**Quantumult X**

```text
https://example.com/api/file/MyRule?target=qx&policy=Global
```

**Surge**

```text
https://example.com/api/file/MyRule?target=surge
```

### 功能说明

- 支持 Surge 风格纯文本、Clash YAML、Quantumult X 等源规则格式。
- 自动合并重复规则，跳过目标客户端不支持的规则。
- 支持根据客户端的 User-Agent 自动识别输出格式，未识别时输出通用纯文本。
- 支持通过 `policy` 参数指定 Quantumult X 的策略名称，默认为 `proxy`。

建议显式指定 `target` 参数，避免客户端 User-Agent 变化影响格式识别。

### 注意事项

- sing-box 引用规则集时使用 `"format": "source"`。
- Mihomo 引用规则集时使用 `behavior: classical`。
- `target` 参数添加在 Sub-Store 生成的文件链接末尾，脚本链接无需修改。
- Node.js 部署的 Sub-Store 需设置环境变量 `SUB_STORE_FRONTEND_BACKEND_PATH`，可将其设为 `/`。

## 节点批量重命名

`rename.js` 用于识别节点地区、添加国旗、自动编号、保留或过滤关键词等。在 Sub-Store 的订阅或组合订阅中添加「脚本操作」，填入以下链接，按脚本头部说明设置 `#` 后的参数。

```text
https://raw.githubusercontent.com/inkzer0/substore-script-shelf/main/rename.js
```

来源：[Keywos 原版](https://raw.githubusercontent.com/Keywos/rule/main/rename.js)，[foriLLL 修改版（2025-08-08）](https://gist.github.com/foriLLL/f07e6063e4cd7543d2e19568fca55647/c6e11701b7e47b9e5881b073bdff78920db06005)。本仓库保存该版本的源码，仅增加来源注释。
