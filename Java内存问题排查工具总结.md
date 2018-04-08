


# pmap anon问题
在pmap时候经常出现anon匿名的内存使用


![pmap-anon](https://github.com/igithu/java-summary/blob/master/images/pmap-anon.png)

这里面特意查了下，根据Stack Overflow上面的解释很多
anon实际上是通过malloc或者mmap底层函数调用接口进行内存分配的，在线程栈里面也会分配很多anon内存部分，




参考文档

[记一次java native memory增长问题的排查](http://blog.2baxb.me/archives/918)

[进程物理内存远大于Xmx的问题分析](http://lovestblog.cn/blog/2015/08/21/rssxmx/)

[Trying to locate a leak! What does anon mean for pmap?](https://stackoverflow.com/questions/1477885/trying-to-locate-a-leak-what-does-anon-mean-for-pmap)