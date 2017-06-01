## Remove Passphrase 

    openssl rsa -in privkey.pem -out cert.pem

## PEM => CRT

    openssl x509 -outform der -in mycert.pem -out mycert.crt

## CRT => PEM

    openssl x509 -outform PEM -in mycert.crt -out mycert.pem 

## JKS => PKCS12

    keytool -importkeystore -srckeystore mycert.jks -destkeystore keystore.p12 -deststoretype PKCS12

## PKCS12 => PEM

    openssl pkcs12 -in keystore.p12  -nodes -nocerts -out mydomain.key
