很多用户想安装项目最新的代码，而不是 [https://github.com/immersive-translate/immersive-translate/releases](release)里的下载包。

这是很明智的选择！用这种方式，你可以始终保持和项目的同步，并且不需要每次都卸载/安装新的压缩包。 每次想更新的时候只需要 `git pull` 即可，以下介绍详细步骤：

## 首次运行

1. 该项目依赖Nodejs构建，所以你应该按照[nodejs官网](https://nodejs.org/en/)的提示，在本机下载 Nodejs 并安装。

打开终端（命令行）
<img width="235" alt="image" src="https://user-images.githubusercontent.com/116051360/202379960-099bc119-4eb6-4c39-8494-30f78bb9a84b.png">

2. 克隆这个仓库：

> 你应该把该仓库存放在一个长期位置中，以 `~/projects` 为例：

```
cd ~/projects
git clone https://github.com/immersive-translate/immersive-translate.git
```
<img width="596" alt="image" src="https://user-images.githubusercontent.com/116051360/202380457-a59724f2-5332-4ff4-b0d8-1741757dcc25.png">

<img width="901" alt="image" src="https://user-images.githubusercontent.com/116051360/202380641-857de506-3ebe-449d-9e1e-90475d3afde0.png">

3. 安装依赖

```bash
cd immersive-translate
npm install
```

4. 本地构建

```
npm run build
```

至此 chrome 和 firefox 的安装包就已经构建好了，它们位于`dist/chrome`,和`dist/firefox` 下。

5. 安装到浏览器

Chrome用户打开扩展管理页面`chrome://extensions`,开启`开发者模式`，然后选择 `加载解压缩的扩展`，选择 `dist/chrome` 文件夹即可。

Firefox用户，打开`about:debugging`页面，点击`此Firefox`，选择`载入临时附加组件`，然后选择`dist/firefox`文件夹即可。

## 更新的时候的操作

当想要更新最新代码的时候，只需要：

```
cd ~/projects/immersive-translate
git pull
npm run build
```
Chrome用户，打开`chrome://extensions`页面，点击`重新载入`图标即可。

Firefox用户，打开`about:debugging`页面，点击`此Firefox`，点击`重载`图标 即可。