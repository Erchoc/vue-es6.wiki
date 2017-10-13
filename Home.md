# Welcome to the vue-es6 wiki!

### 本地环境要求
* 安装有git并配置好全局email和username信息
* 安装有node和npm环境，使用nrm修改npm默认源
* sublime安装javascriptNext插件
* github上新建vue-es6项目仓库

### 搭建vue环境
* `npm i -g webpack vue-cli`
全局安装webpack和vue-cli项目脚手架工具
* `cd ~/ && vue init webpack vue-es6`
进入用户家目录并用vue-cli初始化一个项目
* `cd vue-es6 && npm install`
进入该项目并安装依赖库
* `del .git && git init(windows)`
在windows的dos命令行中删除自带的.git配置文件，并手动初始化git
* `rm -rf .git && git init(macos/linux)`
在windows的dos命令行中删除自带的.git配置文件，并手动初始化git
* `git remote add origin https://github.com/Erchoc/vue-es6.git`
添加远程仓库
* `git add * && git commit -m "vue-cli init done"`
将工作区文件提交为一个版本，放入本地仓库
* `git push origin master`
将本地仓库代码同步到远程仓库
* `npm run dev`
运行vue开发环境，自动打开浏览器访问8080端口，自动监听文件变化

### 注意事项
* 使用vue-cli新建vue项目时不要加入vue-route，Eslint等第三方组件库


