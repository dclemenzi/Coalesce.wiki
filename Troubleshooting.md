# Troubleshooting

## LFLF / CRLF

Switching between Linux and Windows can be problematic with line endings. The following useful command will recursively convert all files to use CRLF (Windows). You can also go reverse using dos2unix.

    find . type f -exec unix2dos {} \;

## CentOS Firewall 

Disable the firewall

    service iptables stop

## Cleanup Files

This command will remove files older then 5 days.

    find . -mtime +5 -exec rm {} \;