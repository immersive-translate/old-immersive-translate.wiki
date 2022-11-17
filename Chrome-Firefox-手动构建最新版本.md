很多用户想安装项目最新的代码，而不是 [https://github.com/immersive-translate/immersive-translate/releases](release)里的下载包。

这是很明智的选择！用这种方式，你可以始终保持和项目的同步，并且不需要每次都卸载/安装新的压缩包。 每次想更新的时候只需要 `git pull` 即可，以下介绍详细步骤：

## 首次运行

1.1 该项目依赖Nodejs构建，所以你应该按照[nodejs官网](https://nodejs.org/en/)的提示，在本机下载 Nodejs 并安装。

1.2 该项目需要有命令行工具
打开终端——运行‘代码’（我直接运行的‘2. 克隆这个仓库’这个代码）——提示下载命令行工具——完成下载,图例如下:

<img width="235" alt="image" src="https://user-images.githubusercontent.com/116051360/202379960-099bc119-4eb6-4c39-8494-30f78bb9a84b.png">
<img width="866" alt="image" src="https://user-images.githubusercontent.com/116051360/202381265-2bbb0881-4bd1-4d23-9966-bb1d94e1dd69.png">
<img width="769" alt="image" src="https://user-images.githubusercontent.com/116051360/202381274-574a6814-0c91-43cc-b68d-d2b14f4f9c10.png">
<img width="553" alt="image" src="https://user-images.githubusercontent.com/116051360/202383342-51815b70-d73d-4a7d-aa46-ed08bb475435.png">

2. 克隆这个仓库：

> 你应该把该仓库存放在一个长期位置中，以 `~/projects` 为例：

```
cd ~/projects
git clone https://github.com/immersive-translate/immersive-translate.git
```
<img width="563" alt="image" src="https://user-images.githubusercontent.com/116051360/202383266-c9dd4bc8-c6bc-4903-a96e-688378828d2c.png">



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
<img width="538" alt="image" src="https://user-images.githubusercontent.com/116051360/202386524-c79dbda2-fdfb-41e6-8cef-714f3dc61ad0.png">


5. 安装到浏览器

Chrome用户打开扩展管理页面`chrome://extensions`,开启`开发者模式`，然后选择 `加载解压缩的扩展`，选择 `dist/chrome` 文件夹即可。
![image](https://user-images.githubusercontent.com/116051360/202387204-e0e8f554-6cd3-4f97-87b7-5a244b19876c.png)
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