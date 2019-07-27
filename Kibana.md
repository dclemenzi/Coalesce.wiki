curl -k --cert /etc/pki/java/temp.pem -XPUT  https://oedevnode06.dev.oedl.tradoc.army.mil:9201/.kibana/azdemo_config/5.4.0 -H 'content-type: application/json' -d '{"buildNum":15063,"defaultIndex":"coalesce-oedocument"}'

curl -k --cert /etc/pki/java/temp.pem -XGET  https://oedevnode06.dev.oedl.tradoc.army.mil:9201/.kibana/azdemo_config/5.4.0