This is a template for loading your Java program as a background process:
```sh
#!/bin/sh
### BEGIN INIT INFO
# Provides:          coyote
# Required-Start:    $local_fs $remote_fs $network $syslog
# Required-Stop:     $local_fs $remote_fs $network $syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# X-Interactive:     true
# Short-Description: Start/stop coyote server
### END INIT INFO
 
case $1 in
    start)
        echo "Starting Coyote ..."
        if [ ! -f /usr/local/coyote/pid ]; then
            nohup java -jar /usr/local/coyote/coyote_server.jar /usr/local/coyote 2>> /dev/null >> /dev/null &
            echo $! > /usr/local/coyote/pid
            echo "Coyote started ..."
        else
            echo "Coyote is already running ..."
        fi
    ;;
    stop)
        if [ -f /usr/local/coyote/pid ]; then
            PID=$(cat /usr/local/coyote/pid);
            echo "Stopping Coyote ..."
            kill $PID;
            echo "coyote stopped ..."
            rm /usr/local/coyote/pid
        else
            echo "Coyote is not running ..."
        fi
    ;;
    restart)
        if [ -f /usr/local/coyote/pid ]; then
            PID=$(cat /usr/local/coyote/pid);
            echo "Stopping Coyote ...";
            kill $PID;
            echo "Coyote stopped ...";
            rm /usr/local/coyote/pid
 
            echo "Starting Coyote ..."
            nohup java -jar /usr/local/coyote/coyote_server.jar /usr/local/coyote 2>> /dev/null >> /dev/null &
            echo $! > /usr/local/coyote/pid
            echo "Coyote started ..."
        else
            echo "coyote is not running ..."
        fi
    ;;
esac
```

The above assumes `/usr/local/` but it can be easily changed to the directory of your choosing.