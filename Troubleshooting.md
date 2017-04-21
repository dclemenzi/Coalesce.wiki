# Troubleshooting

## LFLF / CRLF

Switching between Linux and Windows can be problematic with line endings. The following useful command will recursively convert all files to use CRLF (Windows). You can also go reverse using dos2unix.

<pre-formatted>

    find . type f -exec unix2dos {} \;

</pre-formatted>

## CentOS Firewall 

Disable the firewall

<pre-formatted>

    service iptables stop

</pre-formatted>



