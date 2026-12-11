# clash-config

TINA 的 Clash 配置底座，按 LINUX DO 保姆级教学搭的订阅转换方案。

来源帖：[掰碎了给你讲！Clash配置文件详解（含实战演练）](https://linux.do/t/topic/163682)

## 仓库里有什么

| 文件 | 作用 |
| --- | --- |
| `base.yml` | Clash 基础配置（全局 + DNS）。帖子第 4.1 节完整版，只修了原帖 `fallback` 行的缩进错误，加了 `unified-delay` / `tcp-concurrent`。不含节点。 |
| `lhh-remote.ini` | 订阅转换用的远程配置。帖子第 3 节 `ACL4SSR_Online_Full.ini` 的裁剪版：只留 HK / TW / SG / JP / US 五个地区组，加了 🤖 AI 专线（OpenAI 走美国节点）。 |

## 怎么用（帖子第 4.3 节）

1. 打开订阅转换网站，例如帖子里用的 https://sub.yuju.love
2. 订阅链接栏：填你的机场 / 自建订阅链接
3. 远程配置栏：填本仓库的远程配置地址

```
https://raw.githubusercontent.com/lhh511/clash-config/main/lhh-remote.ini
```

4. 点转换，得到最终 Clash 配置，导入 Clash Verge / Clash Meta 即可。

`lhh-remote.ini` 里的 `clash_rule_base` 已经指向本仓库的 `base.yml`，不用再手动填。

## 分流思路

- 国内、局域网 → 🎯 全球直连
- 广告 → 🛑 广告拦截
- OpenAI → gpt 固定、Gemini → Gemini 固定、Google → 谷歌服务固定、Claude → 🤖 AI 专线（见下节）
- Telegram / YouTube / Netflix / 国外媒体 → 各自的策略组
- 其余国外 → 🚀 节点选择，默认 ♻️ 自动选择
- 兜底 → 🐟 漏网之鱼

地区组按节点名正则自动归组：节点名里要带地区关键词，例如港、台、新加坡、日本、美、洛杉矶等，否则进不了对应地区组。

## 两个教训，写进配置里了

1. **台湾组必须挂进主组**：2026-11-26 发现过，🇹🇼 台湾组建了却没挂进 🚀 节点选择，Google 流量永远走不到台湾。现在主组和 Telegram 组里都有台湾组。
2. **这个仓库是公开模板，别放密钥**：不要把订阅链接、节点 UUID、机场 token 提交进来。节点只在订阅转换那一步注入，转换完的最终配置存在你本地，别上传。

## 固定组（2026-12-11 v2，并入 GPT 优化版）

GPT 优化版完整配置的思路是把容易漂移的关键服务钉死，不再交给机场自动测速：

- OpenAI → **gpt 固定**，默认美国节点
- Gemini（含 Antigravity）→ **Gemini 固定**，默认日本节点
- Google 账号关键域名 → **谷歌服务固定**，默认美国节点
- Claude 等其他 AI → 🤖 AI 专线

模板（本仓库）里这四个组是按地区组拼的，组内第一个即默认。但 `.ini` 表达不了私有完整配置里的精确钉节点：hidden 单节点包装组、`default-selected`、`empty-fallback: REJECT`、DOMAIN + 进程 AND 规则、MESL 订阅源，那些只在私有完整配置 `clash-verge-gpt.yaml` 里，不进这个公开仓库。

注意 `empty-fallback: REJECT` 的代价：固定节点一旦在订阅里改名或下线，对应服务会直接断（REJECT），不会自动降级到别的节点。节点改名后要先去私有配置里改固定组。

## 私有完整配置，不在这个仓库里

`clash-verge-gpt.yaml` 是直接给 Clash Verge 导入的完整配置，含自建节点密钥、机场订阅 token 和 MESL 订阅源，**绝不能提交到这个公开仓库**，也别外传。改订阅、改固定节点都在那份文件里改。

## 改配置

- 想改 DNS、端口、模式：改 `base.yml`
- 想改分流、策略组：改 `lhh-remote.ini`，改完重新转换一次订阅即可，不用动客户端
