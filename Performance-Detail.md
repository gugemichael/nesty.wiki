## Performance Detail

4 apache benchmark(ab) clients. conccurency with 128 connections every ab client using -k (keep-alive)

* `Result`
    
```
total `190,000+` QPS. latency is below 500ms
```

* `Bottleneck`

```
* gson serialize cpu overhead

* Netty writeAndFlush() lock block

* Http Header parse (this may fixed in further version)
```

CPU & Memory

![Cpu & Mem](http://ww4.sinaimg.cn/mw1024/6b63fd61jw1f1phk4uk0ej20g10gx16j.jpg)

as above. In short connection scenario. Netty's tcp's accept Bootstrap(one NioEventLoopGroup) has bottleneck of CPU usage (`ThreadID 9583`)


### JProfiler screenshot:

![java_nesty1.png](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/41c1126b965cb2c147536769451fa0d5.png)![java_nesty2.png](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/f054df7f9ebd7ec6c19fb68b001cde3c.png)![java_nesty3.png](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/27fbc983be2901d681dd2dc4e0258b9c.png)![java_nesty4.png](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/43a8e1eaf701e7559dd6c707d8739e14.png)![java_nesty5.png](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/23f65d22b6c2c9507e4fdd75b30f69ee.png)![java_nesty6.png](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/a3173ebc9d7b54184bd27c411e2fcf10.png)