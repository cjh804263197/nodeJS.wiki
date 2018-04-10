# 获取http POST请求参数及路径
POST：POST数据比GET大得多，POST最大能够发送1G，而GET最大只能是http头部大小32k
由于POST数据是分段发送的，因此在服务端有两个监听事件，一个是数据到达(可以被触发多次)，一个是数据全部到达(只触发一次)
![](http://ww1.sinaimg.cn/large/d8f33188ly1fq7ylx1o15j20hc0cwjso.jpg)
# node.js 模块化
1. 系统模块：http、querystring、url
1. 自定义模块
1. 包管理器
[node官方API文档](https://nodejs.org/dist/latest-v8.x/docs/api/)
### 比较重要有用的一些模块：
1. Crypto 加密
1. Event 事件
1. Net 网络操作
1. OS 操作系统相关信息
1. Path 处理文件路径
1. Stream 流操作
1. Timers 定时器
1. ZLIB 压缩文件
# 自定义模块
在自定义模块中需要搞清楚以下三点：
1. 模块组成
1. npm是什么？
1. 怎样发布自己的模块
### 模块的组成
模块主要是由require(模块的引入)、exports(模块的输出)组成
#### require
require是用来引入模块的，既可以引入自己写的模块，又可以引入系统模块，当引入自己的模块需要加上./，如果有’./’,则从当前目录中找，如果没有’./’，则先从系统模块中找如果没有找到则从node_modules中找
![](http://ww1.sinaimg.cn/large/d8f33188ly1fq7z0fqt4gj20lq07i0te.jpg)
***
Star 如果在自己项目中不想加’./‘则将自定义模块放入到node_modules文件夹下
***
#### exports
exports是用来将模块进行输出的，是用来配合require来使用的

![](http://ww1.sinaimg.cn/large/d8f33188ly1fq7z53mda0j20e6056wem.jpg)
#### module
module是用来批量输出模块的，当输出模块较多时，使用module.exports来进行批量模块输出
![](http://ww1.sinaimg.cn/large/d8f33188ly1fq7z88391ij20hw07c3zc.jpg)
### npm
npm的全称是NodeJS Package Manager(NodeJS包管理器)，其主要有两个优势，第一、提供一个统一下载途径，第二、自动下载依赖
#### npm 命令
下载 npm intstall XXX
卸载 npm uninstall XXX
### 发布自己的模块
在npm中发布自己的模块主要有两个重要的步骤：
1. npm init —初始化npm发布包的格式
1. npm publish —发布