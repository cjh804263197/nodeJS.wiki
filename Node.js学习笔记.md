# 获取http POST请求参数及路径
POST：POST数据比GET大得多，POST最大能够发送1G，而GET最大只能是http头部大小32k
由于POST数据是分段发送的，因此在服务端有两个监听事件，一个是数据到达(可以被触发多次)，一个是数据全部到达(只触发一次)
![](http://ww1.sinaimg.cn/large/d8f33188ly1fq7ylx1o15j20hc0cwjso.jpg)