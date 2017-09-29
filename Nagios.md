# NRPE Client

https://assets.nagios.com/downloads/nagioscore/docs/nrpe/NRPE.pdf

## Configuration 

    /etc/sysconfig/nrpe.cfg

    command[check_tomcat]=/usr/local/nrpe/libexec/check_procs -C tomcat -c 1:1
    command[check_opt1]=/usr/local/nrpe/libexec/check_disk -w 20% -c 10% -p /opt1

## Troubleshooting

    netstat -at | egrep "nrpe|5666"

    /usr/local/nagios/libexec/check_nrpe -H localhost

## IA Audit Directory Plugin

    ./check_log_dir -p /db/edb_audit/ -q statement:.*((create|drop|alter).*(function|procedure|package|trigger|table)|(enable|disable).*trigger)

<pre>

ECHO="/bin/echo"
GREP="/bin/egrep"
DIFF="/usr/bin/diff"
TAIL="/usr/bin/tail"
CAT="/bin/cat"
RM="/bin/rm"
CHMOD="/bin/chmod"
TOUCH="/bin/touch"

PROGNAME=`/bin/basename $0`
PROGPATH=`echo $0 | sed -e 's,[\\/][^\\/][^\\/]*$,,'`
REVISION="1.0"

. $PROGPATH/utils.sh

print_usage() {
    echo "Usage: $PROGNAME [-i] -p dir -q query"
    echo "Usage: $PROGNAME --help"
    echo "Usage: $PROGNAME --version"
}

print_help() {
    print_revision $PROGNAME $REVISION
    echo ""
    print_usage
    echo ""
    echo "Log file pattern detector plugin for Nagios that scans an entire directory. This plugin uses check_log_ext creating *.nagios files which contain the diffs. It will also create last_epoch.nagios within the specified directory to store state as to when it was last ran so only files that have been modified need to be compared."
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

#logfile=$1
#oldlog=$2
#query=$3
exitstatus=$STATE_WARNING #default
checkcase='true'
while test -n "$1"; do
    case "$1" in
        --help|h)
            print_help
            exit $STATE_OK
            ;;
        --version|v)
            print_revision $PROGNAME $REVISION
            exit $STATE_OK
            ;;
        -p)
            path=$2
            shift
            ;;
        --query|-q)
            query=$2
            shift
            ;;
        -i)
           checkcase='false'
            ;;
        *)
            echo "Unknown argument: $1"
            print_usage
            exit $STATE_UNKNOWN
            ;;
    esac
    shift
done

exitstatus=$STATE_OK

if [ -e "${path}/last_epoch.nagios" ]; then
    last_epoch=$(<"${path}/last_epoch.nagios")

    if [ -z $last_epoch ]; then
        echo 'Invalid Epoch'
        last_epoch=0
    fi

else
    echo 'Initializing...'
    last_epoch=0
fi
current_epoch=$(date +%s)
mins_since_last_epoch=$((($current_epoch-$last_epoch)/60 + 1))

echo "Last Scanned: $(date -u -d @${last_epoch}) ($mins_since_last_epoch minutes ago)"

#find $path -type f -mmin -$mins_since_last_epoch | grep -v .nagios
for filename in $(find $path -not -path '*/\.*' -type f -mmin -$mins_since_last_epoch | grep -v .nagios)
do
    result=$($PROGPATH/check_log_ext -i -F $filename -O ${filename}.nagios -q $query)
    status=$?

    if [ $status -gt $exitstatus ]; then
        # Return the largest error
        exitstatus=$status
        echo "$result IN $filename"
    fi

done

# Save Current Epoch
echo $current_epoch > "${path}/last_epoch.nagios"

exit $exitstate

</pre>

## IA Service Shutdown Plugin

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