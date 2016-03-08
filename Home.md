* [[Performance Detail]]

## Performance Detail

4 apache benchmark(ab) clients. conccurency with 128 connections every ab client.

Result:
    `10,500+` QPS per ab client. total `40,000+` QPS. latency is below 5ms

CPU & Memory

![Cpu & Mem](http://ww4.sinaimg.cn/mw1024/6b63fd61jw1f1phk4uk0ej20g10gx16j.jpg)

as above. Netty's tcp's accept Bootstrap(one NioEventLoopGroup) has bottleneck of CPU usage (`ThreadID 9583`)