# Hongjia Chen 的学术主页

解压后可以在你电脑上的浏览器打开 `index.html` 预览。头像图片 `photo.jpg` 和公开版 CV `cv.pdf` 都放在页面同一目录。

## 更新已上线的主页

打开 `hongjiachen2004/hongjiachen2004.github.io` 仓库，选择 **Add file → Upload files**，将解压后的 `index.html`、`styles.css`、`photo.jpg`、`cv.pdf` 和 `README.md` 上传到仓库根目录。提交到 `main` 后，GitHub Pages 会自动重新部署 `https://hongjiachen2004.github.io/`。

## 在 GitHub Pages 发布

1. 在 GitHub 创建一个公开仓库，命名为 `你的用户名.github.io`。把用户名换成你账号的小写 GitHub 用户名，初始化选项保持默认。
2. 在空仓库里点击 **uploading an existing file**，将解压后的 `index.html`、`styles.css`、`photo.jpg`、`cv.pdf` 和 `README.md` 上传到仓库根目录，点击 **Commit changes**。
3. 打开仓库的 **Settings → Pages**。把 **Source** 设为 **Deploy from a branch**，选择 **main** 和 **/(root)**，点击 **Save**。若上传时使用了其他默认分支，则选该分支。
4. 等部署成功后，从 **Settings → Pages** 点击 **Visit site**，或访问 `https://你的用户名.github.io/`。提交到同一分支的后续修改会自动重新部署。

如果已在使用同名主页仓库，可以在新的公开项目仓库（例如 `academic-homepage`）里按同样的方法发布，地址为 `https://你的用户名.github.io/academic-homepage/`。

## 补充公开资料

- **简介、研究经历和奖项**。直接编辑 `index.html` 中的对应段落。
- **头像**。将新图片命名为 `photo.jpg`，上传到仓库根目录。图片尺寸有变化时，同步更新 `index.html` 里图片标签的 `width` 和 `height`。
- **CV**。把更新后的公开版 PDF 命名为 `cv.pdf`，上传到仓库根目录。
- **联系方式**。在 `index.html` 的页首编辑邮箱和电话。GitHub 和 Google Scholar 链接位于 Profiles 部分。
