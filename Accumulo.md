## Start Hadoop

1. Using putty connect to VM
1. su - hadoop
1. qi-start

## Shell Commands

1. Using putty connect to VM
1. su - hadoop
1. accumulo shell -u root
1. Enter password

https://accumulo.apache.org/1.4/user_manual/Shell_Commands.html

## Drop Coalesce Tables

    droptable -f -p Coalesce.*

## Admin console

port 50095


<pre>
bin/geomesa export -c CoalesceSearch -i oedl -u oe_user -f coalesce -a objectkey -q "objectkey='46e77615-1758-41e0-a1d2-e85e13682c0b'" 
</pre>
<pre>
bin/geomesa export -c CoalesceSearch -i oedl -u oe_user -f coalesce-a objectkey -q "name='NGrams'" bin/geomesa export -c CoalesceSearch -i oedl -u oe_user -f ngramsrecordset -a objectkey -q "name='NGrams'"
</pre>
