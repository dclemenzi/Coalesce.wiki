<pre>
'https://oedevnode06.dev.oedl.tradoc.army.mil:9201/_cat/indices/coalesce*/?pretty'
</pre>


<pre>
 curl -k --cert "/etc/pki/java/temp.pem" -s -iX POST 'https://oedevnode06.dev.oedl.tradoc.army.mil:9201/coalesce-ngrams/recordset/_search/?pretty' -d '{
  "_source" : [ "coalesceentity.objectkey", "ngramsrecordset.degree", "ngramsrecordset.documentkey.keyword" ],
  "aggs" : {
        "documents" : {
            "terms" : {"field" : "ngramsrecordset.documentkey.keyword"},
	    "aggs" : {
		"degrees": {
	            "terms" : {"field" : "ngramsrecordset.degree"},
                    "aggs" : {
                    "my_filter": {
                       "bucket_selector": {
  
                           "script": "params.doc_count > 1"
                        }
                    }
                    }
                }
            }

        }
    }
}'
</pre>