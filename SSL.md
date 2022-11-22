# Pulling CA Chain

    openssl s_client -showcerts -verify 5 -connect <hostname>:<port> < /dev/null

# Generating Certificates

Shell scripts using openssl are located within the Coalesce repo under the scripts/jks directory. The first step is to create a certificate authority (CA) that will be used to sign our client and server certificates. Run the following answering the prompts. 

    ./create-ca.sh

Then we will update the host.txt file with a list of users and hosts that need certificates generated. The format is as follows: 

    <alias>:<host>:<ip>

For client certificates the host should equal the alias. Once updated run the following to generate the jks:

    ./create-private.sh

To export the certificate and private key from the keystore run the following command: 

    ./create-key.sh



# Useful Commands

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

## p7b => PEM

    openssl pkcs7 -print_certs -in Certificates_PKCS7_v5.4_DoD.pem.p7b -out certificate.pem

## Download CA

    openssl s_client -showcerts -servername $HOST -connect $HOST:443 </dev/null 2>/dev/null|openssl x509 -outform PEM > $HOST.pem

## Add Site to Truststore

<pre>
read -p "Hostname: " HOST

openssl s_client -showcerts -servername $HOST -connect $HOST:443 </dev/null 2>/dev/null|openssl x509 -outform PEM > $HOST.pem

</pre>

## View Server's Certificate

<pre>

echo | openssl s_client -servername google.com -connect google.com:443 |  sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p'

</pre>

## Client Cert Debugging

<pre>
openssl s_client -connect $HOST:443 -tls1 -key dclemenzi3.key -cert dclemenzi3.crt -CAfile ca.crt -state -debug | less
</pre>

## Verify Client Auth

<pre>
openssl x509 -in /path/to/client/cert -noout -purpose | grep 'SSL client :'
</pre>

<pre>
/*-
 * CA checks common to all purposes
 * return codes:
 * 0 not a CA
 * 1 is a CA
 * 2 basicConstraints absent so "maybe" a CA
 * 3 basicConstraints absent but self signed V1.
 * 4 basicConstraints absent but keyUsage present and keyCertSign asserted.
 */
</pre>

## Verify Public Keys

<pre>
openssl pkey -in my.key -pubout -outform pem | sha256sum
openssl req  -in my.csr -pubkey -noout -outform pem | sha256sum
openssl x509 -in my.crt -pubkey -noout -outform pem | sha256sum
</pre>

## Export DoS CA

<pre>
openssl pkcs7 -inform DER -in <name>.p7c -text -print_certs -out <name>.pem
</pre>

## Create CSR

<pre>
openssl req -new -key my.key -out my.csr
</pre>

## View CRT

<pre>
 sudo openssl x509 -noout -text -in my.crt
</pre>

## View CSR

<pre>
openssl req -in my.csr -noout -text
</pre>