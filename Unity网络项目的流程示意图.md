MVC 架构，简单理解就是增删改查，
1. 如果操作是增删改，那首先是V层通知C层进行M修改，C层修改M，M通知V层更新数据。
2. 如果是查，那V层去M层获取数据就可以了。
交互远离如下：
![](http://wx2.sinaimg.cn/large/805f74b0gy1fpunhdgwe5j20l50vamzf.jpg)