# 个人主页 · 上线到 GitHub Pages

**已上线：https://anqier27.github.io** （仓库 `Anqier27/Anqier27.github.io`，main 分支自动部署，改完文件提交后约 1 分钟生效）

这套页面是一个单文件静态站，`index.html` 里已经写好全部样式和动效，不需要 npm、不需要编译，上传到 GitHub 就能访问。

## 目录里有什么

```
personal-site/
├── index.html      页面本体（改内容只改这一个文件）
├── photo.jpg       证件照裁剪版，660×660 方图
├── resume.pdf      产品版简历，点"查看简历 PDF"按钮时打开
└── README.md       本说明
```

## 上线步骤（一次性，约 5 分钟）

**1. 注册 GitHub 账号**（已经有就跳过）
打开 https://github.com 注册，用户名建议用真名拼音，例如 `anqier`，它会出现在你的网址里。

**2. 新建仓库**
- 点右上角 `+` → `New repository`
- `Repository name` 填 **`你的用户名.github.io`**，比如用户名是 `anqier`，就填 `anqier.github.io`
- 可见性选 **Public**（私有仓库用不了免费 Pages）
- 勾选 `Add a README file`，点 `Create repository`

**3. 上传文件**
- 进入仓库，点 `Add file` → `Upload files`
- 把 `index.html`、`photo.jpg`（有的话）、`resume.pdf`（有的话）拖进去
- 下方 `Commit changes` 直接点绿色按钮

**4. 开启 Pages**
- 仓库顶部 `Settings` → 左侧 `Pages`
- `Source` 选 **Deploy from a branch**
- `Branch` 选 **main**，目录选 **/(root)**，点 `Save`

**5. 等 1-2 分钟**
回到 `Actions` 标签能看到一次部署记录，跑完就可以访问：

```
https://你的用户名.github.io
```

如果打开是 404，等两分钟再刷新一次，首次部署通常要一两分钟。

## 以后怎么改

- **改文字**：在 GitHub 网页里点开 `index.html` → 右上角铅笔图标 → 改完 `Commit changes`。也可以本地改好后重新 `Upload files` 覆盖。
- **换照片**：把你的证件照命名为 `photo.jpg`，上传覆盖即可。建议先裁成正方形，脸在画面上方。
- **换简历**：上传 `resume.pdf` 覆盖。
- **本地预览**：直接双击 `index.html`，用浏览器打开就能看，不需要服务器。

## 改内容时要注意

1. **内容已定稿**：页面不再有占位文字。改文案时直接在 `index.html` 里搜对应句子替换即可，加粗用 `<strong>` 包裹。
2. **不要留真手机号**：GitHub Pages 是公开页面，任何人都能爬。建议只放邮箱，手机号等 HR 主动联系时再给。
3. **文件名区分大小写**：GitHub 是 Linux 服务器，`Photo.jpg` 和 `photo.jpg` 是两个文件，别改错。
4. **不要改动 `<head>` 里的相对路径**：`photo.jpg`、`resume.pdf` 都写成了相对路径，只要文件放在同一层目录就能读到。
5. **想加新章节**：复制一段 `<div class="proj glass tilt reveal">…</div>` 就是一张项目卡；复制 `<div class="exp reveal">…</div>` 就是一段实习。章节编号 `01`-`06` 在 `.sec-no` 里改。
6. **导航菜单**：`nav` 和 `.mobile-menu` 里各有六个链接，加章节时两处都要同步加。

## 可选：绑自己的域名

有域名的话，`Settings → Pages → Custom domain` 填域名，再按提示到域名服务商加一条 CNAME 记录指向 `你的用户名.github.io`。没有就跳过，GitHub 的免费域名够用。

