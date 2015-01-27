The below instructions assume you have the services split out across multiple hosts. You may need to change the ports if you have more than one service on a host (and update the jmxtrans json file to match).

### Data Node JMX Configuration

Edit /etc/hadoop/conf/hadoop-env.sh and find the following lines:

    # Extra Java runtime options.  Empty by default.
    HADOOP_OPTS="-Djava.net.preferIPv4Stack=true ${HADOOP_OPTS}"

Add the following block of text directly below:

    ### JMX settings
    export JMX_OPTS=" -Dcom.sun.management.jmxremote.authenticate=false \
        -Dcom.sun.management.jmxremote.ssl=false \
        -Dcom.sun.management.jmxremote.port"
    export HADOOP_DATANODE_OPTS="$JMX_OPTS=8006 $HADOOP_DATANODE_OPTS"

### Name Node JMX Configuration

Same as Data Node except use this block of text:

    ### JMX settings
    export JMX_OPTS=" -Dcom.sun.management.jmxremote.authenticate=false \
        -Dcom.sun.management.jmxremote.ssl=false \
        -Dcom.sun.management.jmxremote.port"
    export HADOOP_NAMENODE_OPTS="$JMX_OPTS=8006 $HADOOP_NAMENODE_OPTS"

### Job Tracker JMX Configuration

Same as Data Node except use this block of text:

    ### JMX settings
    export JMX_OPTS=" -Dcom.sun.management.jmxremote.authenticate=false \
        -Dcom.sun.management.jmxremote.ssl=false \
        -Dcom.sun.management.jmxremote.port"
    export HADOOP_JOBTRACKER_OPTS="$JMX_OPTS=8007 $HADOOP_JOBTRACKER_OPTS"

### Task Tracker JMX Configuration

Same as Data Node except use this block of text:

    ### JMX settings
    export JMX_OPTS=" -Dcom.sun.management.jmxremote.authenticate=false \
        -Dcom.sun.management.jmxremote.ssl=false \
        -Dcom.sun.management.jmxremote.port"
    export HADOOP_TASKTRACKER_OPTS="$JMX_OPTS=8007 $HADOOP_TASKTRACKER_OPTS"

### Everything on a single node

    ### JMX settings
    export JMX_OPTS=" -Dcom.sun.management.jmxremote.authenticate=false \
        -Dcom.sun.management.jmxremote.ssl=false \
        -Dcom.sun.management.jmxremote.port"
    export HADOOP_NAMENODE_OPTS="$JMX_OPTS=8006 $HADOOP_NAMENODE_OPTS"
    export HADOOP_SECONDARYNAMENODE_OPTS="$HADOOP_SECONDARYNAMENODE_OPTS"
    export HADOOP_DATANODE_OPTS="$JMX_OPTS=8007 $HADOOP_DATANODE_OPTS"
    export HADOOP_BALANCER_OPTS="$HADOOP_BALANCER_OPTS"
    export HADOOP_JOBTRACKER_OPTS="$JMX_OPTS=8008 $HADOOP_JOBTRACKER_OPTS"
    export HADOOP_TASKTRACKER_OPTS="$JMX_OPTS=8009 $HADOOP_TASKTRACKER_OPTS"
