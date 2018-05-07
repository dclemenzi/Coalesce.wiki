PMESII

    curl -X POST -H "Content-Type: application/json" -d '["hello"]' http://oeservices:5000/score

Save Template

    curl -X POST -H "Content-Type: application/xml" -d @13654d11-ab3b-30a4-88c7-f795e4a5182d http://oeservices:8181/cxf/data/templates/13654d11-ab3b-30a4-88c7-f795e4a5182d.xml

Retrieve Template

    curl -X GET -H "Content-Type: application/xml" http://localhost:8181/cxf/data/templates/13654d11-ab3b-30a4-88c7-f795e4a5182d.xml

HTTPS

    curl -k --cert /etc/pki/java/temp.pem 'https://node08:9202/?pretty'