### Release 3.0 (May 10, 2015) 

* Issues Fixed: [#135](https://github.com/debasishg/scala-redis/issues/135), [#139](https://github.com/debasishg/scala-redis/issues/139), [#140](https://github.com/debasishg/scala-redis/issues/140)
* API Changes: HyperLogLog APIs now return ```Option```. Sorry for the change in API, but the previous version would cause ```NullPointerException``` in pipelining.

### Release 2.9 (December 15, 2012) 

**Features:**
* Runs in Scala 2.10.0-RC5, 2.9.2 and 2.9.1
* Added some features of Redis 2.6
* Pull Requests Merged: [#52](https://github.com/debasishg/scala-redis/pull/52), [#54](https://github.com/debasishg/scala-redis/pull/54), [#59](https://github.com/debasishg/scala-redis/pull/59)
* Issues Closed: [#52](https://github.com/debasishg/scala-redis/issues/52), [#53](https://github.com/debasishg/scala-redis/issues/53), [#54](https://github.com/debasishg/scala-redis/issues/54), [#56](https://github.com/debasishg/scala-redis/issues/56), [#57](https://github.com/debasishg/scala-redis/issues/57), [#58](https://github.com/debasishg/scala-redis/issues/58), [#59](https://github.com/debasishg/scala-redis/issues/59)


### Release 2.8 (November 11, 2012) 

**Features:**
* Runs in Scala 2.10.0-RC2, 2.9.2 and 2.9.1
* Added some features of Redis 2.6
* Pull Requests Merged: [#45](https://github.com/debasishg/scala-redis/pull/45), [#49](https://github.com/debasishg/scala-redis/pull/49), [#50](https://github.com/debasishg/scala-redis/pull/50)
* Issues Closed: [#42](https://github.com/debasishg/scala-redis/issues/42), [#44](https://github.com/debasishg/scala-redis/issues/44), [#45](https://github.com/debasishg/scala-redis/issues/45), [#46](https://github.com/debasishg/scala-redis/issues/46), [#47](https://github.com/debasishg/scala-redis/issues/47), [#48](https://github.com/debasishg/scala-redis/issues/48), [#49](https://github.com/debasishg/scala-redis/issues/49), [#50](https://github.com/debasishg/scala-redis/issues/50), [#51](https://github.com/debasishg/scala-redis/issues/51)


### Release 2.7 (September 22, 2012) 
1. Pull Requests Merged: [#23](https://github.com/debasishg/scala-redis/pull/23), [#25](https://github.com/debasishg/scala-redis/pull/25), [#27](https://github.com/debasishg/scala-redis/pull/27), [#28](https://github.com/debasishg/scala-redis/pull/28), [#29](https://github.com/debasishg/scala-redis/pull/29), [#34](https://github.com/debasishg/scala-redis/pull/34), [#35](https://github.com/debasishg/scala-redis/pull/35), [#36](https://github.com/debasishg/scala-redis/pull/36), [#41](https://github.com/debasishg/scala-redis/pull/41)
2. Issues Closed: [#26](https://github.com/debasishg/scala-redis/issues/26), [#33](https://github.com/debasishg/scala-redis/issues/33), [#38](https://github.com/debasishg/scala-redis/issues/38), [#39](https://github.com/debasishg/scala-redis/issues/39), [#40](https://github.com/debasishg/scala-redis/issues/40)

***

_**Note: Issue #41 (via pull request #41) will cause some existing APIs / clients to break. But it had to be done to ensure proper data type usage for commands like INCR. Note an integer in redis is a signed 64-bit, this is Long in Scala. Treating it like an Int will cause problems in many cases.**_

