## List Foreign Keys

<pre>
select
    concat(table_name, '.', column_name) as 'foreign key',
    concat(referenced_table_name, '.', referenced_column_name) as 'references',
    constraint_name as 'constraint name'
from
    information_schema.key_column_usage
where
    referenced_table_name is not null;
</pre>

## List Settings

    SHOW VARIABLES;
    SHOW SESSION VARIABLES LIKE "%timeout%";

## Change Max Connections

   set global max_connections = 200;

## Show Connections

   show processlist;