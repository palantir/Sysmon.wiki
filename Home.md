![Palantir Logo](/palantir/Sysmon/wiki/palantir-masthead.png)

# Sysmon - lightweight platform monitoring for Java VMs #

## About #

Sysmon is a lightweight platform monitoring tool.  It's designed to gather performance data (CPU, disks, network, etc.) from the host running the Java VM.  This data is gathered, packaged, and published via Java Management Extensions (JMX) for access using the JMX APIs and standard tools (such as [jconsole](http://download.oracle.com/javase/6/docs/technotes/guides/management/jconsole.html) or [jmxtrans](http://code.google.com/p/jmxtrans/)).

Sysmon can be run as a standalone daemon or as a library to add platform monitoring to any application.

Currently, Linux is the only platform for which monitoring has been implemented.  However, building new or porting existing monitors to other Unix or Unix-like platforms should be pretty straightforward.
 
## Get it #

* Clone via [github](/palantir/sysmon/) - `git clone git@github.com:palantir/Sysmon.git`
* Download latest official release: [0.9-prerelase](/palantir/Sysmon/zipball/0.9-prelease)

## Build it from source #

Sysmon uses [maven](http://maven.apache.org/) to manage its external dependencies and handle building the software from source.  It should build on any system that has `maven` and a proper JDK installed; however, unit tests will only attempt to run on Linux (as they are Linux-dependent).

To build the project, just go into the top-level directory and type `mvn`.  Output of the build will be in a created directory named `target/dist`.

## Documentation #

* [Documentation](wiki/Documentation) - usage and examples for users of this library
* [Design/Extending for other Platforms](wiki/Developers) - Design documentation and guidelines for developers wishing to change or extend the framework
* [Javadoc](http://palantir.github.com/Sysmon/apidocs/) API documentation
