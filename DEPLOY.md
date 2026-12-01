# palmrealm-site

Palm Realm（掌中洞天）的**公开法务页**。只放 HTML，不放任何源码、不放 APK。

## 首页文件

| 文件 | 用途 | Google Play 哪一项要求 |
|---|---|---|
| `index.html` | 落地页，三个入口 | 商店列表「网站」可填 |
| `privacy.html` | 隐私政策 | 商店列表必填「隐私政策 URL」 |
| `terms.html` | 用户协议 | 非必需，但审核常会点 |
| `delete-account.html` | 账号注销说明 | 「账号删除」必填「网页注销链接」 |

## 开 Pages（一次，5 分钟）

1. 本仓库 → **Settings** → 左侧 **Pages**
2. Source 选 **Deploy from a branch**
3. Branch 选 **main**，目录选 **/ (root)**，Save
4. 等 1–2 分钟，访问 `https://laujinjin840816-stack.github.io/palmrealm-site/`

## 上线前必须改两处

1. `REPLACE_ME@example.com` 共 4 处（index 1 处、privacy 2 处、delete-account 2 处）→ 换成真实可收信的邮箱。
2. `privacy.html` 第 4.1 条现在写「数据存储于中华人民共和国境内的服务器」。若后端实际部署在境外（Cloudflare / Supabase），**必须改成境外机房所在地**（如「新加坡」），否则与事实不符，也容易被审核对照出来。

## 不要做的事

- 不要在这个仓库里放源码、keystore、APK/AAB。公开仓库 = 任何人可下载。
- 不要加 MIT / Apache 许可证文件。没有许可证 = 保留所有权利；加了反而等于授权别人使用。

## 源码仓库在哪

私有，不在本研究仓库。本地路径有变化时以最新推送为准。
