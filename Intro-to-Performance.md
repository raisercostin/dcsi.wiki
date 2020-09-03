BigO notation is important on understanding when performance should be a concern and when not.

![](https://www.geeksforgeeks.org/wp-content/uploads/mypic.png)

Basically is [[premature optimization|principles#poe---premature-optimization-is-evil]] when the BigO(n) is kept the same (meaning differ by a constant).
Is not premature optimization when the BigO is changed.

- Something to have in mind when [["prematurely optimizing" stuf|principles#poe---premature-optimization-is-evil]] something is the relative magnitude between operations
  ![cpu latency](https://rianjs.net/ext/computing-cycles-normalize-to-seconds-latency.png)
  - see https://swetava.wordpress.com/2018/10/21/latency-numbers-every-programmer-should-know/
  - https://colin-scott.github.io/personal_website/research/interactive_latency.html
  - [![](https://i.imgur.com/8LIwV4C.jpeg)](https://imgur.com/8LIwV4C)


Performance refers to several aspects that are described well at https://en.wikipedia.org/wiki/Computer_performance

To improve performance you can
- [[profile|Intro to Profiling]]
- configure
  - cpu & memmory - https://blogs.oracle.com/java-platform-group/java-se-support-for-docker-cpu-and-memory-limits
- microbenchmarking
  - https://www.slideshare.net/ConstantineNosovsky/nosovsky-java-microbenchmarking

# Tools
- Siege is an open source regression test and benchmark utility https://github.com/JoeDog/siege

# Technologies
## Javascript
- https://medium.com/outsystems-experts/beyond-memory-leaks-in-javascript-d27fd48ae67e
- https://www.smashingmagazine.com/2012/11/writing-fast-memory-efficient-javascript/#timers
- https://developers.google.com/web/tools/chrome-devtools/evaluate-performance/reference#record

## Reactive
- analysis https://kamilszymanski.github.io/resources-utilization-in-reactive-services/