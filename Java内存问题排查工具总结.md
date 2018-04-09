# NativeMemoryTracking
NMT(NativeMemoryTracking)是HotSpot JVM提供跟踪内存的工具，配置到当前环境变量后，可以用jcmd就可以跟踪当前JVM进程内存的事情情况；根据[官方文档](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/nmt-8.html)，目前的发布的版本不支持跟踪第三方Native code使用的内存。







# pmap anon问题
在pmap时候经常出现anon匿名的内存使用


* 000000005d0fd000      12       0       0 -----    [ anon ]
* 000000005d100000    1016      96      96 rw---    [ anon ]
* 000000005d1fe000      12       0       0 -----    [ anon ]
* 000000005d201000    1016      96      96 rw---    [ anon ]
* 0000000770000000 2359296  594260  594260 rw---    [ anon ]
* 00007f67a4800000  118784   11464   11464 rw---    [ anon ]
* 00007f67abd7d000      80      24       0 r-x--  libz.so.1.2.3




这里面特意查了下，根据Stack Overflow上面的解释很多
anon实际上是通过malloc或者mmap底层函数调用接口进行内存分配的，如果看到很多分配内存大小一样的anon，一般都是在线程栈里面也会分配的内存部分



参考文档

[记一次java native memory增长问题的排查](http://blog.2baxb.me/archives/918)

[进程物理内存远大于Xmx的问题分析](http://lovestblog.cn/blog/2015/08/21/rssxmx/)

[gperftools做堆外内存分析（案例JVM Inflater 内存泄漏分析）](http://www.dylan326.com/2017/09/28/gperftools/)

[Trying to locate a leak! What does anon mean for pmap?](https://stackoverflow.com/questions/1477885/trying-to-locate-a-leak-what-does-anon-mean-for-pmap)