# hello-vscode

一个从零搭起来的静态网页练习项目 —— 用来走通 **VS Code → 本地 Git → GitHub → 公网发布** 这条完整链路。

## 🔗 在线预览

**<https://liusunking.github.io/hello-vscode/>**

点开就能看，不需要登录 GitHub。

---

## 这个项目是干什么的

不追求网页多复杂，重点是把"代码怎么从我的电脑跑到互联网上"亲手做一遍。

做完之后可以独立完成：写文件 → 版本管理 → 云端备份 → 发布上线。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 网页本体，HTML + CSS 写在同一个文件里，双击即可在浏览器打开 |
| `README.md` | 当前这份说明 |

## 链路示意

```
本地文件  index.html
   │  git add / git commit   （存到本地仓库）
   ▼
本地 Git 仓库
   │  git push   （走 SSH，端口 443）
   ▼
GitHub 仓库  liusunking/hello-vscode
   │  GitHub Pages 自动构建
   ▼
公网网址  liusunking.github.io/hello-vscode
```

## 日常三步

1. 改文件，`Ctrl+S` 保存
2. 提交：`git add .` → `git commit -m "改了什么"`
3. 同步：`git push`（VS Code 里叫「同步更改」）

推送后约 1 分钟网站自动重建；如果页面没变，按 `Ctrl+F5` 强制刷新。

## 环境

- Windows + Visual Studio Code（中文界面）
- Git for Windows
- 认证方式：SSH 密钥。本地网络下 GitHub 的 HTTPS 会被重置，所以改走 `ssh.github.com:443`

## 学习记录

- 装 VS Code，换成中文界面
- 装 Git，配好身份信息
- 生成 SSH 密钥并挂到 GitHub，用 `ssh -T git@github.com` 验证通过
- 建仓库、首次推送、验证网页上线

---

内容仅用于个人学习与流程练习。
