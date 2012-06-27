# Troubleshooting
# Logs

Follow the server logs in case of errors: 
* apache-tomcat-x/logs/catalina.out
* apache-tomcat-x/logs/asgard.log

If you cannot determine the solution, search the [Asgard Google group](http://groups.google.com/group/AsgardUsers) for the error. If you don't find a solution, post your question there.

# Increase JVM heap size for larger accounts
If your account contains a large number of cloud objects you might need to increase Asgard’s memory footprint. It’s also advisable to change the JVM garbage collection settings. To do make these changes, create a setenv.sh file in apache-tomcat-x/bin/ similar to the following code block, then restart Tomcat.

```
    if [ "$1" == "start" ]; then
            export JAVA_OPTS=" \
            -verbose:sizes \
            -Xmx4g -Xms4g \
            -Xmn2g \
            -XX:MaxPermSize=128m \
            -XX:+HeapDumpOnOutOfMemoryError \
            -XX:-UseGCOverheadLimit \
            -XX:+ExplicitGCInvokesConcurrent \
            -XX:+PrintGCDateStamps -XX:+PrintGCDetails \
            -XX:+PrintTenuringDistribution \
            -XX:+CMSClassUnloadingEnabled \
            -XX:+UseConcMarkSweepGC \
        "
    else
        export JAVA_OPTS=""
    fi
```

# Get a thread dump from Tomcat
If you want to diagnose the state of a misbehaving server, run this command to dump the current threads to catalina.out:

```kill -3 `ps -ef | grep java.*tomcat | grep -v grep | awk '{print$2}'` &```

# Kill Tomcat process if stuck
On Mac or Linux, if shutdown.sh does not successfully stop Tomcat, run this command to kill the Tomcat process:

```kill -9 `ps -ef | grep java.*tomcat | grep -v grep | awk '{print$2}'` &```

# Known Issues
## Asgard fails on Java 7
Users have reported this error when running Asgard on Java 7.
```java.lang.IncompatibleClassChangeError: the number of constructors during runtime and compile time for java.io.PrintWriter do not match. Expected 8 but got 9```
Currently Asgard is only tested with Java 6.

## Asgard hangs in OpenJDK
Some users have reported problems when running OpenJDK. There have been incompatibilities between Grails and OpenJDK, so switching your JAVA_HOME to Sun/Oracle JDK can fix some problems.