# Hongjia Chen 的学术主页

解压后可以在你电脑上的浏览器打开 `index.html` 预览。页面由 `index.html` 和 `styles.css` 组成，直接上传就能部署。

## 在 GitHub Pages 发布

1. 在 GitHub 创建一个公开仓库，命名为 `你的用户名.github.io`。把用户名换成你账号的小写 GitHub 用户名，初始化选项保持默认。
2. 在空仓库里点击 **uploading an existing file**，将解压后的 `index.html`、`styles.css`、`README.md` 上传到仓库根目录，点击 **Commit changes**。已有文件的仓库可以用 **Add file → Upload files**。
3. 打开仓库的 **Settings → Pages**。把 **Source** 设为 **Deploy from a branch**，选择 **main** 和 **/(root)**，点击 **Save**。若上传时使用了其他默认分支，则选该分支。
4. 等部署成功后，从 **Settings → Pages** 点击 **Visit site**，或访问 `https://你的用户名.github.io/`。提交到同一分支的后续修改会自动重新部署。

如果已在使用同名主页仓库，可以在新的公开项目仓库（例如 `academic-homepage`）里按同样的方法发布，地址为 `https://你的用户名.github.io/academic-homepage/`。

## 补充公开资料

- **简介、研究经历和奖项**。直接编辑 `index.html` 中的对应段落。
- **头像**。把 `photo.jpg` 上传到和 `index.html` 同一目录，然后用下面这一行替换带有 `portrait-placeholder` 的整个 `div`。使用其他文件名时同步修改 `src`。

  ```html
  <img class="portrait" src="./photo.jpg" alt="Hongjia Chen">
  ```

- **CV 和链接**。在 `index.html` 的 Contact 部分，把相应的 `<dd>…</dd>` 替换为实际链接。CV 示例使用上传到同一目录的 `cv.pdf`。

  ```html
  <dd><a href="./cv.pdf">CV (PDF)</a></dd>
  <dd><a href="mailto:YOUR_PUBLIC_EMAIL">YOUR_PUBLIC_EMAIL</a></dd>
  <dd><a href="https://github.com/YOUR_USERNAME">GitHub profile</a></dd>
  ```

  Google Scholar 使用同样的写法，将 `href` 改成你的公开主页网址。照片、CV 和联系方式可在首次发布之后添加。
