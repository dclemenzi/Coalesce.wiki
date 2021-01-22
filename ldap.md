<pre>
    /home/dclemenzi-admin\@nrtio.com/ldapmetrics.sh
</pre>

<pre>
date=2018-08-01
current=`date +"%Y-%m-01"`
echo "$date to $current"
while [ "$date" != $current ]; do
  start=`echo  ${date} | cut -d- --output-delimiter '' -f 1,2,3`

  date=$(date -I -d "$date + 1 month")

  end=`echo  ${date} | cut -d- --output-delimiter '' -f 1,2,3`

  count=`ldapsearch -H ldapi:// -LLL -Q -Y EXTERNAL -b "ou=DCGS-A,dc=us,dc=army,dc=mil" "(&(uid=*)(pwdChangedTime<=${end}000000Z)(pwdChangedTime>=${start}000000Z))" dn | wc -l`
  echo "${start} ${count}"
done
</pre>

## Troubleshoot Connection

<pre>
ldapwhoami -H ldap://albp-bcw1.nrtio.com -x -ZZ -d -1
</pre>
