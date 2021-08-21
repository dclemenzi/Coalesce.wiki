# Troubleshooting

## Test Connection

1. Open Powershell
1. test-netconnection -computername <hostname> -port <port_number>

`nc -zv <hostname> <port>`


## LFLF / CRLF

Switching between Linux and Windows can be problematic with line endings. The following useful command will recursively convert all files to use CRLF (Windows). You can also go reverse using dos2unix.

    find . type f -exec unix2dos {} \;

## CentOS Firewall 

Disable the firewall

    service iptables stop

## Determine Port

    lsof -Pan -p <PID> -i

## Determine PID

    netstat -ano | grep <Port>

## Cleanup Files

Command to show disk usage

    df -h

Command to show file usage

    du --max-depth=1

Command to remove files older then 5 days.

    find . -mtime +5 -exec rm {} \;

Piping commands

   ps -ef | grep <String> | gawk '{print $2}' | xargs kill

## Add line if not found

    awk -v s="<param>=<value>" '/^<param>/{f=1;$0=s}7;END{if(!f)print s}' <File>

https://stackoverflow.com/questions/20267910/how-to-add-a-line-in-sed-if-not-match-is-found

## Replace Parameter Value
     find . -name "*" -type f | xargs sed -i -e 's/^\(rsssite.lastdate=\).*/\12000-01-01T00\:00\:00.000Z/'
## Delete Line
    find . -name "*" -type f | xargs sed -i -e '/rsssite.lastdate/d'
## Prevent SSH Timeout

1. vim ~/.ssh/config
1. add 'ServerAliveInterval 60'

## Docker Log-in

aws ecr get-login --no-include-email --region us-east-1

## Connections

    netstat -ant | grep 9200 | grep EST | wc -l

## Citadel Restriction Log
    find /var/log/nginx/ -type f -name error.log | xargs grep "Citadel denies access:" | grep -v oedevnode02.dev.oedl.tradoc.army.mil | uniq

# Prune Directories from Find

    find . -type d -name "node_modules" -prune -o -type d -name "target" -prune -o -type d -name "build" -prune -o -type d -name "lib" -prune -o  -type d -name ".settings" -prune -o 

# User Accounts
### List 
    cat /etc/shadow
    cat /etc/passwd | grep -v nologin

### Sudo Log
    sudo journalctl --since "2019-10-24" _COMM=sudo | grep -v pam_

# Comparing Artifacts
    sdiff --width 160 <(unzip -l -v impulse.war | cut -c 1-9,59-,49-57 | sort -k3) <(unzip -l -v irems-app-3.10.1.war | cut -c 1-9,59-,49-57 | sort -k3)

#Citadel

## Users

     find /var/log/nginx/ -type f -name "access.*" | xargs zgrep -v oedevnode | grep CN | sed -E "s/.*CN=(.+?),OU=.*/\\1/g" | sort | uniq

### Permissions

    find / -perm /go=wx

## Extract and Process UUIDs

    grep -E -o '[0-9a-fA-F]{8}\-[0-9a-fA-F]{4}\-[0-9a-fA-F]{4}\-[0-9a-fA-F]{4}\-[0-9a-fA-F]{12}' json > keys
    while read p; do touch "sync/${p}"; done < keys

## User's Account Info

    chage -l demouser

https://www.cloudibee.com/change-password-expiry-in-linux/

## List Number of Threads

    while /bin/true;do ls /proc/9039/task | wc -l; sleep 5; done

## System Performance 

For disk usage:

    sar -d 2 110
    
The sar command gives you all sorts of useful system activity. For example, for general CPU usage:

    sar -u 2 10

## Thread Count

    top -H -p (process id)