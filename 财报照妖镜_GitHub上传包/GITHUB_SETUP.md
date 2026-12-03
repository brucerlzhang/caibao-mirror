# GitHub 上传与展示设置清单

本文件给你（仓库所有者）用，上传时照着做即可。**除特别说明外，不要改动 `index.html`。**

---

## 一、建仓库时这样填

| 项目 | 建议填写 |
|---|---|
| Repository name | `caizhao-mirror`（或 `caizhao-pro`） |
| Description（About） | `财报照妖镜 · 收费版：输入 A 股代码自动拉财报，把 38 个科目换算成五力 18 项参考值，公式与权重全程摊开。纯前端单文件、本地计算、3 次免费 + 授权码解锁。` |
| 公开 / 私有 | **Public**（做产品展示）；若只想自己备份选 Private |
| Add a README file | **不要勾**（本地已有 README，勾了会冲突） |
| Add .gitignore | **不要选**（本地已有） |
| License | **不要选**（这是付费产品，用仓库里的自定义 `LICENSE`） |
| Website | `https://caizhao-pay.app.workbuddy.host/?sharecode=NJVAXEKPFQ` |

### Topics（仓库 About 右侧齿轮里加）

```
financial-analysis  financial-statements  stock-screening  value-investing
a-shares  fundamental-analysis  frontend-only  single-file  javascript  fintech
```

---

## 二、上传方式（三选一）

### 方式 A：网页拖拽（最省事）

1. 打开 <https://github.com/dashboard> → 右上 `+` → **New repository**，按上表填好并创建
2. 进入空仓库 → `Add file` → **Upload files**
3. 把 `GitHub_caizhao-mirror` 目录里的**全部文件**拖进去（共 6 类：`index.html`、`README.md`、`LICENSE`、`GITHUB_SETUP.md`、`.gitignore`、`assets/` 下 4 张图）
4. 填 Commit message：`Initial commit: 财报照妖镜收费版` → **Commit changes**

> Windows 小坑：`.gitignore` 是隐藏文件，资源管理器要先勾「查看 → 显示 → 隐藏的项目」才看得到。**别把本机其他目录的文件拖进去。**

### 方式 B：命令行（以后好维护）

```bash
cd "C:/Users/zrl/WorkBuddy/2026-11-27-17-31-01/GitHub_caizhao-mirror"
git init
git add .
git commit -m "Initial commit: 财报照妖镜收费版"
git branch -M main
git remote add origin https://github.com/<你的用户名>/caizhao-mirror.git
git push -u origin main
```

GitHub **不接受账号密码**：Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token，勾 `repo`，生成后复制；push 时用户名填 GitHub 用户名、密码栏粘 token。Token 不要写进任何文件，也不要发给别人。

### 方式 C：让 WorkBuddy 直接推

在对话里启用 GitHub 连接器并授权，之后说一句「把仓库推上去」即可，无需手动填 token。

---

## 三、上传前自检（重要）

- [ ] 仓库里**只有** `index.html` / `README.md` / `LICENSE` / `GITHUB_SETUP.md` / `.gitignore` / `assets/`
- [ ] `index.html` 中不含 `PRIVATE`、`privateKey`、`BEGIN PRIVATE KEY`
- [ ] 没有上传 `.license_private_key.pem`、`财报照妖镜_授权码生成器_本地保管.html`
- [ ] 没有上传 `pay.html`、`收款中转页_模板.html` 或任何收款码图片
- [ ] 页面「购买授权」链接是线上绝对地址，clone 后点击能打开收款页

> **红线**：签名私钥或发码工具一旦传上公开仓库，任何人都能自签授权码，付费体系当场作废；而且 git 历史删不掉，只能当作已泄露、立刻轮换密钥。收款页内含个人微信收款码，公开仓库会直接暴露。

---

## 四、上传后设置

1. **About / Topics / Website**：按第一节补齐，GitHub 首页才会显示完整产品信息
2. **GitHub Pages**（可选）：Settings → Pages → Deploy from a branch → `main` / `/ (root)` → Save
3. **验证**：打开 Pages 链接或在线体验链接，点「载入演示数据」，确认五力明细正常显示；再点「购买授权」，确认能跳到收款页
4. **README 里的截图**：`assets/` 下图片必须一起上传，否则 README 图片会裂

> Pages 默认域名国内访问不稳定，给国内客户用仍建议以国内静态托管为主入口。

---

## 五、以后更新代码

改完 `index.html` 后，重新走一次方式 B 的 `git add . && git commit && git push`；或用方式 A 重新上传同名文件覆盖。截图更新时记得同步 `assets/`。

**注意**：本地 `发布_财报照妖镜/index.html` 与仓库里的 `index.html` 有两处差异——仓库版的购买链接改成了线上绝对地址（因为仓库不含收款页）。若从本地重新复制覆盖，记得把这两处链接改回来，否则 clone 后购买按钮会 404。
