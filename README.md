# 个人主页（GitHub Pages）

`index.html` 是单文件自包含页面，无需构建、无外部依赖、不加载任何第三方字体或脚本。

## 一、先改三个地方

打开 `index.html`，全文搜索 `TODO`：

1. `YOUR NAME` → 你的英文名（如 Yifan Sun）
2. `YOUR_EMAIL@zju.edu.cn` → 你要公开的邮箱，出现两次（显示文字和 `mailto:` 链接）
3. 可选：拿到 ORCID 后，取消 `ORCID` 那一行注释并填入 16 位号码

改完用浏览器双击打开看一眼，确认姓名和邮箱都在首屏可见——这一点是 ACL 表单那栏要的。

## 二、发布成 https://1sunever.github.io

因为你已经有 SSH key（`~/.ssh/id_ed25519`）且 git 已配置 `insteadOf` 改写，推送走 SSH 即可，不用输密码。

```powershell
Set-Location -LiteralPath "C:\Users\OMEN\Doubao\chats\2026-12-15\new-chat-4\homepage"
git init
git add index.html README.md
git commit -m "personal homepage"
git branch -M main
git remote add origin git@github.com:1sunever/1sunever.github.io.git
git push -u origin main
```

**前提**：先在 GitHub 网页上新建一个仓库，名字必须**一字不差**是 `1sunever.github.io`（用户主页仓库），不要勾选 README / .gitignore / license，保持空仓库。

推送完成后：

1. 进仓库 → `Settings` → 左侧 `Pages`
2. `Source` 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`，保存
3. 等 1–2 分钟，访问 `https://1sunever.github.io/`，首次可能缓存旧状态，刷新一下

以后改内容只要 `git add . ; git commit -m "update" ; git push`，1 分钟内自动重新发布。

## 三、填进 ACL 表单

| 表单字段 | 填什么 |
|---|---|
| 主页网址 | `https://1sunever.github.io/` |
| ORCID URL | 注册后的 `https://orcid.org/0009-XXXX-XXXX-XXXX` |
| LinkedIn 网址 | 有就填，没有留空 |
| Google Scholar / DBLP / Semantic Scholar / ACL 选集 / 维基百科 | 留空 |

## 四、顺手可以改的

- GitHub 个人资料页（`github.com/settings/profile`）目前 Name、Bio、Location、Website 都是空的。建议把 Name 填上、Website 填主页地址，这样从 GitHub 点进来能看到同一个身份，审稿人交叉核对时更可信。
- 仓库 `About` 栏（右上齿轮）可以把项目一句话描述补全，主页里已经引用过，但仓库自身看着更完整。