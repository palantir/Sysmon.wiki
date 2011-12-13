> Disclaimer: Palantir Technologies is not affiliated with, endorsed or sponsored by [Palantir.net](http://palantir.net/), Inc.
> Palantir.net's website is http://palantir.net

![Palantir Logo](/palantir/Sysmon/wiki/palantir-masthead.png)

## Working on the project in Eclipse #

See [these instructions](Working on the project using Eclipse) to get Sysmon up and running in [Eclipse](http://eclipse.org)

## Features/Design #

Sysmon takes a lightweight approach to systems monitoring.  In practice, this means that no native code is used.  While it may cause certain interesting implementation details, it's a huge win in terms of portability and safety. Using native code to make system calls would require compiling native code for every conceivable combination of architecture and OS version.  Additionally, native code introduces instability to the VM - incorrectly written native code can easily crash the VM, taking down the entire application.

In order to avoid those pitfalls, the included Linux implementation of Sysmon employs a combination of reading data out of the [/proc](http://linux.die.net/man/5/proc) filesystem and forking off the existing platform monitoring tools (e.g. [iostat](http://linux.die.net/man/1/iostat)) while reading their output.

### Object Model #

[SysmonDaemon](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/SysmonDaemon.java) - top level class and holder of the `main()`.  This class figures out which platform the VM is running on, instantiates the platform specific monitor and starts it up.  Can be run as a standalone program or used as component embedded in a larger program.

[SystemMonitor](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/SystemMonitor.java) - Implement this interface to build a platform monitor.  This class is responsible for verifying the execution environment and starting up all the of the individual [Monitors](http://palantir.github.com/Sysmon/apidocs/index.html?com/palantir/opensource/sysmon/Monitor.html) for the current platform.
 
[Monitor](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/Monitor.java) - Instances of this interface are the actual monitors of the platform metrics.   Usually, they include a background thread that polls the host platform.  `Monitors` can also be run standalone to just measure a particular set of values rather than running all available `Monitors` for current host platform via `SystemMonitor` or `SysmonDaemon`.

### Monitor Lifecycle #

Construction of a [Monitor](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/Monitor.java) object must not start any background processes. `startMonitoring()` must be called to start up the background routines.

A call to `stopMonitoring()` will shut down and clean up any background processes and data processing threads.

Monitor objects should not be restarted.  While it might be possible build restartable `Monitor` objects, the safe practice is to discard them after calling `stopMonitoring()`

## Linux Implementation #
The Linux monitoring implementation, ([com.palantir.opensource.sysmon.linux.LinuxMonitor](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/linux/LinuxMonitor.java)), currently implements the following types of monitoring:

* [Diskspace](http://palantir.github.com/Sysmon/apidocs/index.html?com/palantir/opensource/sysmon/linux/LinuxDiskspaceJMXWrapper.html) - how full the different block devices in the system are.
* [Entropy Pool](http://palantir.github.com/Sysmon/apidocs/index.html?com/palantir/opensource/sysmon/linux/LinuxEntropyLevelJMXWrapper.html) - how much entropy is available in the [entropy pool](http://linux.die.net/man/4/random)
* [IO Statistics](http://palantir.github.com/Sysmon/apidocs/index.html?com/palantir/opensource/sysmon/linux/LinuxIOStatJMXWrapper.html) - measures of reads, writes, and disk utilization, as provided by [iostat](http://linux.die.net/man/1/iostat).
* [Load Average](http://palantir.github.com/Sysmon/apidocs/index.html?com/palantir/opensource/sysmon/linux/LinuxLoadAverageJMXWrapper.html) - the one, ten, and fifteen minuted load averages
* [Network statistics](http://palantir.github.com/Sysmon/apidocs/index.html?com/palantir/opensource/sysmon/linux/LinuxNetStatJMXWrapper.html) - measures of network traffic.
* [Linux VM statistics](http://palantir.github.com/Sysmon/apidocs/index.html?com/palantir/opensource/sysmon/linux/LinuxVMStatJMXWrapper.html) - performance measurements of the Linux virtual machine (not the Java VM), as provided by [vmstat](http://linux.die.net/man/8/vmstat)


## Extending for other platforms #

Extending this framework for other platforms should be a fairly straightforward process.  Each type of platform monitor is implemented in its own class that implements the [Monitor](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/Monitor.java) interface. 

All the `Monitor` classes for a given platform are managed by a class that implements [SystemMonitor](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/SystemMonitor.java) - that class is responsible for instantiating the individual `Monitors` at runtime.

Each `SystemMonitor` is integrated into the [SysmonDaemon](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/SysmonDaemon.java) by adding an appropriate platform detection section to `SysmonDaemon#determinePlatformMonitor()`.  That method does the runtime selection of which `SystemMonitor` to invoke.

See [LinuxMonitor](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/linux/LinuxMonitor.java) as an example of a `SystemMonitor` implementation.  [LinuxEntropyLevelJMXWrapper](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/linux/LinuxEntropyLevelJMXWrapper.java) is a simple example (reads from a file) of a `Monitor`; [LinuxVMStatJMXWrapper](/palantir/Sysmon/blob/master/src/com/palantir/opensource/sysmon/linux/LinuxVMStatJMXWrapper.java) is more complex example - it runs [vmstat](http://linux.die.net/man/8/vmstat) in a background thread and reads its output.


