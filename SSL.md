## Remove Passphrase 

    openssl rsa -in privkey.pem -out cert.pem

## PEM => CRT

   openssl x509 -outform der -in mycert.pem -out mycert.crt

## CRT => PEM

   openssl x509 -outform PEM -in mycert.crt -out mycert.pem 