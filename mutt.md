## Sending an Email

    echo <Body> | mutt -s "<Subject>" <Email Address>

Example

    /usr/bin/psql -U enterprisedb omega -tAc "SELECT id, command_tag, object_type, schema_name, object_identity FROM audit_ddl_command WHERE sent = false;" | while IFS='|' read -ra row
    do
      for i in "${row[@]}"; do
        echo -n "${i} "
      done | mutt -s "omega's schema has been modified: id=${row[0]}, schema=${row[3]}, command=${row[1]}, identity=${row[4]}" root@dss-dev

      /usr/bin/psql -U enterprisedb omega -qtAc "UPDATE audit_ddl_command SET sent = true WHERE id = ${row[0]}"

    done

