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
