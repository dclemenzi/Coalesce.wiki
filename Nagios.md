# NRPE Client

## Configuration 

/etc/sysconfig/nrpe.cfg

    command[check_tomcat]=/usr/local/nrpe/libexec/check_procs -C tomcat -c 1:1
    command[check_opt1]=/usr/local/nrpe/libexec/check_disk -w 20% -c 10% -p /opt1

## IA Service Shutdown

<pre>
#!/bin/sh

PROGNAME=`/bin/basename $0`
PROGPATH=`echo $0 | sed -e 's,[\\/][^\\/][^\\/]*$,,'`
REVISION="1.0"

. $PROGPATH/utils.sh

print_usage() {
    echo "Usage: $PROGNAME -w warn -c crit -p path -s servicename"
    echo "Usage: $PROGNAME --help"
}

print_help() {
    print_revision $PROGNAME $REVISION
    echo ""
    print_usage
    echo ""
    echo "Shuts down the specified service when the disk size reaches critical level."
    echo ""
    support
}

# Make sure the correct number of command line
# arguments have been supplied

if [ $# -lt 1 ]; then
    print_usage
    exit $STATE_UNKNOWN
fi

# Grab the command line arguments

while test -n "$1"; do
    case "$1" in
        --help|-h)
            print_help
            exit $STATE_OK
            ;;
        --version|-V)
            print_revision $PROGNAME $REVISION
            exit $STATE_OK
            ;;
        -p)
            path=$2
            shift
            ;;
        -s)
            service=$2
            shift
            ;;
        -w)
            warn=$2
            shift
            ;;
        -c)
            crit=$2
            shift
            ;;
        *)
            echo "Unknown argument: $1"
            print_usage
            exit $STATE_UNKNOWN
            ;;
    esac
    shift
done

result=$($PROGPATH/check_disk -w $warn -c $crit -p $path)
exitstatus=$?

if [ $exitstatus == $STATE_CRITICAL ]; then

    #Shutdown the service
    systemctl stop $service
    systemctl mask $service

    echo "${result} | Masking: ${service}"

else

    echo $result

fi

exit $exitstatus

</pre>