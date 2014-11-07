# Application Profiling with YourKit

1. [Application profiling purposes](#app-profiling-purposes)
2. [YourKit setup](#yourkit-setup)
3. [Basic profiling](#basic-profiling)
4. [Detailed profiling](#detailed-profiling)

## Application profiling purposes

It is very important to see _the big picture_ of how your application works, how much resources it consumes and what is the health of the application. This is especially critical for production systems, in which the errors or stoppages during the application lifecycle are strongly undesirable.

But there is a good reason to see _the big picture_ during the application development stage to take a better control of, for example, leaking memory resources or CPU usage. This is not a subject of _premature optimisation_ but the subject to identify hardly visible programming insufficiencies and weaknesses. There is also a good time to monitor application health before releasing new major version to identify which parts of the application can be optimised.

This is `application profiling` all about. And [YourKit](http://www.yourkit.com/) is one of the most comprehensive and stable profilers at Java profiling market.

## YourKit setup
To profile the remote / local application by YourKit the best way is to include YourKit agent in the application during its startup and then connect to the instrumented application using YourKit GUI.

> Also there are capabilities to instrument the application during its normal lifecycle, but it has some limitations, especially when profiling is performed remotely (see [Attaching profiler agent to a running JVM](http://www.yourkit.com/docs/java/help/attach_agent.jsp)).

1. To add profiler agent to the application:
 1. install YourKit to the application host;
 2. include JVM parameter `-agentpath:YOURKIT_HOME_DIR/bin/linux-x86-64/libyjpagent.so` or `-agentpath:YOURKIT_HOME_DIR\bin\win32\yjpagent.dll` to app startup script (based on the app host's OS and CPU architecture).

2. To start application profiling GUI:
 1. install YourKit to the profiling host;
 2. start YourKit GUI and provide a lisence key (required);
 3. connect to the profiled application (either choose from the list of local applications of select `Connect to remote application...` and enter _host_).

## Basic profiling

The basic profiling is intended to identify major application problems such as high CPU / memory utilisation, garbage collection problems, sockets, database connections and queries overflows etc. In most cases basic profiling is sufficient to investigate that problems and make appropriate decisions about the application logic, which cause that problems.

### CPU usage

Select some CPU intensive range to identify which java methods cause excessive utilisation.

[[yourkit_profiling_images/CPU-basic.png]]

### Memory usage

Memory tab shows a basic view of utilised memory with a separation to Old Generation and Eden Space, which are covered by All Allocated Pools. The Old Generation shows the objects that have survived after the garbage collection. Eden Space shows the objects that have been created recently and should be collected soon. All Allocated Pools show how much additional memory space JVM uses to be comfortable with garbage collection.

[[yourkit_profiling_images/memory-basic.png]]

### Garbage collection

Intensive garbage collection or its high frequency shows that there is no enough memory to efficiently process the data, which is created during application lifecycle.

[[yourkit_profiling_images/garbage-collection-basic.png]]

### Performance charts

Performance charts include sockets, database connections / statements / preparedStatements, input / output streams, servlet requests and others. They are very useful when some of that resources are leaking or badly responsive.

[[yourkit_profiling_images/perf-charts-sockets.png]]

## Detailed profiling

To capture more details of CPU or memory usage there are comprehensive tools: CPU and memory snapshots. They can be analysed from different perspectives and give us more accurate calculations.

> There are capabilities to calculate some CPU / memory details during application normal lifecycle, but it has some limitations, especially when profiling is performed remotely (see _Start CPU profiling_ and _Start Object Allocation Recording_ buttons).

The snapshots can be huge -- their sizes are approximate to the sizes of the application memory, that is why we should be comfortable with the bandwidth (to transfer the snapshot from the remote host) and the disk / memory space (at the remote / local host).

[[yourkit_profiling_images/memory-snapshot.png]]

[[yourkit_profiling_images/cpu-snapshot.png]]