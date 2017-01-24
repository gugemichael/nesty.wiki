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