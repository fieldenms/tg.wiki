# Application Profiling with YourKit

1. [Application profiling purposes](#app-profiling-purposes)
2. [YourKit setup](#yourkit-setup)
  1. [Installation and license](#installation-and-license)
  2. [Involving profiling agent](#involving-profiling-agent)

## Application profiling purposes

It is very important to see _the big picture_ of how your application works, how much resources it consumes and what is the health of the application. This is especially critical for production systems, in which the errors or stoppages during the application lifecycle are strongly undesirable.

But there is a good reason to see _the big picture_ during the application development stage to take a better control of, for example, leaking memory resources or CPU usage. This is not a subject of _premature optimisation_ but the subject to identify hardly visible programming insufficiencies and weaknesses. There is also a good time to monitor application health before releasing new major version to identify which parts of the application can be optimised.

This is `application profiling` all about. And [YourKit](http://www.yourkit.com/) is one of the most comprehensive and stable profilers at Java profiling market.