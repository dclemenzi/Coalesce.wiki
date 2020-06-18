<pre>
 curl -k --cert "/etc/pki/java/temp.pem" -s -iX POST 'https://oedevnode06.dev.oedl.tradoc.army.mil:9201/coalesce-ngrams/recordset/_search/?pretty' -d '{
  "_source" : [ "coalesceentity.objectkey" ],
  "size" : 0,
  "aggs" : {
        "documents" : {
            "terms" : {"field" : "ngramsrecordset.documentkey.keyword"},
	    "aggs" : {
                "filter": {
		  "bucket_selector": {
		    "buckets_path": {
		      "doc_count": "_count"
		    },
		    "script": "params.doc_count > 3"
		  }
		}
            }
        }
    }
}' | grep -P -o '[0-9a-f]{8}\b-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-\b[0-9a-f]{12}'  >> keys
</pre>

<pre>
 curl -k --cert "/etc/pki/java/temp.pem" -s -iX GET 'https://oedevnode06.dev.oedl.tradoc.army.mil:9201/_cat/indices/coalesce*/?pretty'	
</pre>

<pre>
curl -k --cert "/etc/pki/host/public.pem" -s -iX GET 'https://dspcnode06:9201'
</pre>
