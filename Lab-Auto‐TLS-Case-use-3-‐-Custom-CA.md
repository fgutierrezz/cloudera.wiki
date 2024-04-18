## Step 1 : Create certificate authority (CA) :

`openssl genrsa -out ca.key 8192`

`openssl req -new -x509 -days 1826 -extensions v3_ca -key ca.key -out ca.crt -subj "/C=CL/ST=Valparaiso/L=Valparaiso/O=Cloudera/OU=Consulting/CN=Root CA"`

`mkdir -p -m 0700 /root/CA/{certs,crl,newcerts,private}`

`mv ca.key /root/CA/private;mv ca.crt /root/CA/certs`

`touch /root/CA/index.txt; echo 1000 > /root/CA/serial`

`chmod 0400 /root/CA/private/ca.key``

`vi /etc/pki/tls/openssl.cnf`

[...]
[ CA_default ]
dir            = /root/CA/        # Change this path to a dir we created in previous step
[...]

## Step 2: Create private key and CSR / Login to each host and generate certificates :

`mkdir /var/tmp/SSL; cd /var/tmp/SSL`

`openssl genrsa -out $(hostname -f).key 2048`

`openssl req -new -sha256 -key hostname -f.key -out hostname -f.csr -subj "/C=IN/ST=KR/L=BLR/O=Cloudera/OU=Consulting/CN=hostname -f"`

`openssl req -in $(hostname -f).csr -noout -text`

## Step 3:
Copy from each host the files generated to host 1 (CM server ) 

`scp ./* root@c1562-node1.lab.com:/var/tmp/SSL`

## Step 4: Generate CA signed certificate for each host ( Execute in CM host )
Host #1

`openssl x509 -req -CA /root/CA/certs/ca.crt -CAkey /root/CA/private/ca.key -in c1562-node1.lab.com.csr -out c1562-node1.lab.com.crt -days 600 -CAcreateserial`

`openssl x509 -in c1562-node1.lab.com.crt -noout -text`

 
Host #2
`openssl x509 -req -CA /root/CA/certs/ca.crt -CAkey /root/CA/private/ca.key -in c1562-node2.lab.com.csr -out c1562-node2.lab.com.crt -days 600 -CAcreateserial`

`openssl x509 -in c1562-node2.lab.com.crt -noout -text`

Host #3

`openssl x509 -req -CA /root/CA/certs/ca.crt -CAkey /root/CA/private/ca.key -in c1562-node3.lab.com.csr -out c1562-node3.lab.com.crt -days 600 -CAcreateserial`

`openssl x509 -in c1562-node3.lab.com.crt -noout -text`

Host #4

`openssl x509 -req -CA /root/CA/certs/ca.crt -CAkey /root/CA/private/ca.key -in c1562-node4.lab.com.csr -out c1562-node4.lab.com.crt -days 600 -CAcreateserial`

`openssl x509 -in c1562-node4.lab.com.crt -noout -text`

Host #5
`openssl x509 -req -CA /root/CA/certs/ca.crt -CAkey /root/CA/private/ca.key -in c1562-node5.lab.com.csr -out c1562-node5.lab.com.crt -days 600 -CAcreateserial`

`openssl x509 -in c1562-node5.lab.com.crt -noout -text`
## Step 4: Create PKCS12 keystore and convert it to JKS. ( Execute in CM host ) 
cd /var/tmp/SSL

Host #1 
`openssl pkcs12 -export -inkey c1562-node1.lab.com.key -in c1562-node1.lab.com.crt -certfile /root/CA/certs/ca.crt -out c1562-node1.lab.com.pfx`
`Pass: changeit `

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -list -keystore c1562-node1.lab.com.pfx -storetype PKCS12 -v`

`Pass: changeit `

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -v -importkeystore -srckeystore c1562-node1.lab.com.pfx -srcstoretype PKCS12 -destkeystore c1562-node1.lab.com.jks -deststoretype JKS -srcalias 1 -destalias c1562-node1.lab.com`

Host #2

`openssl pkcs12 -export -inkey c1562-node2.lab.com.key -in c1562-node2.lab.com.crt -certfile /root/CA/certs/ca.crt -out c1562-node2.lab.com.pfx`

`Pass: changeit `

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -list -keystore c1562-node2.lab.com.pfx -storetype PKCS12 -v`

`Pass: changeit `

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -v -importkeystore -srckeystore c1562-node2.lab.com.pfx -srcstoretype PKCS12 -destkeystore c1562-node2.lab.com.jks -deststoretype JKS -srcalias 1 -destalias c1562-node2.lab.com`

Host #3

`openssl pkcs12 -export -inkey c1562-node3.lab.com.key -in c1562-node3.lab.com.crt -certfile /root/CA/certs/ca.crt -out c1562-node3.lab.com.pfx`

`Pass: changeit `

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -list -keystore c1562-node3.lab.com.pfx -storetype PKCS12 -v`

`Pass: changeit `

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -v -importkeystore -srckeystore c1562-node3.lab.com.pfx -srcstoretype PKCS12 -destkeystore c1562-node3.lab.com.jks -deststoretype JKS -srcalias 1 -destalias c1562-node3.lab.com`

Host #4

`openssl pkcs12 -export -inkey c1562-node4.lab.com.key -in c1562-node4.lab.com.crt -certfile /root/CA/certs/ca.crt -out c1562-node4.lab.com.pfx`

`Pass: changeit `

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -list -keystore c1562-node4.lab.com.pfx -storetype PKCS12 -v`

`Pass: changeit `

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -v -importkeystore -srckeystore c1562-node4.lab.com.pfx -srcstoretype PKCS12 -destkeystore c1562-node4.lab.com.jks -deststoretype JKS -srcalias 1 -destalias c1562-node4.lab.com`

Host #5

`openssl pkcs12 -export -inkey c1562-node5.lab.com.key -in c1562-node5.lab.com.crt -certfile /root/CA/certs/ca.crt -out c1562-node5.lab.com.pfx`

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -list -keystore c1562-node5.lab.com.pfx -storetype PKCS12 -v`

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -v -importkeystore -srckeystore c1562-node5.lab.com.pfx -srcstoretype PKCS12 -destkeystore c1562-node5.lab.com.jks -deststoretype JKS -srcalias 1 -destalias c1562-node5.lab.com`
`## Step 5: Create Truststore or import CA cert in existing truststore`

`/usr/java/jdk1.8u372-b07-cloudera/bin/keytool -import -keystore truststore.jks -file /root/CA/certs/ca.crt -alias ClouderaRootCA -storepass changeit`
## Step 6: Activate Auto-TLS ( Execute in CM host )  Using Custom Custom RootCA

`echo "changeit" > /root/CA/truststore.pwd`

`echo "changeit" > /root/CA/key.pwd`

`chown cloudera-scm:cloudera-scm /root/* -R`

`curl -i -v -uadmin:<PASSWORD> -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{`

`"location" : "/root/CA",`
`"customCA" : true,`
`"interpretAsFilenames" : true,`
`"cmHostCert" : "/var/tmp/SSL/c1562-node1.lab.com.crt",`
`"cmHostKey" : "/var/tmp/SSL/c1562-node1.lab.com.key",`
`"caCert" : "/root/CA/certs/ca.crt",`
`"keystorePasswd" : "/root/CA/key.pwd",`
`"truststorePasswd" : "/root/CA/truststore.pwd",`
`"trustedCaCerts" : "/root/truststore.jks",`
`"hostCerts" : [ {`
`"hostname" : "c1562-node1.lab.com",`
`"certificate" : "/var/tmp/SSL/c1562-node1.lab.com.crt",`
`"key" : "/var/tmp/SSL/c1562-node1.lab.com.key"`
`}, {`
`"hostname" : "c1562-node2.lab.com",`
`"certificate" : "/var/tmp/SSL/c1562-node2.lab.com.crt",`
`"key" : "/var/tmp/SSL/c1562-node2.lab.com.key"`
`}, {`
`"hostname" : "c1562-node3.lab.com",`
`"certificate" : "/var/tmp/SSL/c1562-node3.lab.com.crt",`
`"key" : "/var/tmp/SSL/c1562-node3.lab.com.key"`
`}, {`
`"hostname" : "c1562-node4.lab.com",`
`"certificate" : "/var/tmp/SSL/c1562-node4.lab.com.crt",`
`"key" : "/var/tmp/SSL/c1562-node4.lab.com.key"`
`}, {`
`"hostname" : "c1562-node5.lab.com",`
`"certificate" : "/var/tmp/SSL/c1562-node5.lab.com.crt",`
`"key" : "/var/tmp/SSL/c1562-node5.lab.com.key"`
`} ],`
`"configureAllServices" : "true",`
`"sshPort" : 22,`
`"userName" : "root",`
`"password" : "<PASSWORD>"`
`}' 'http://c1562-node1:7180/api/v41/cm/commands/generateCmca' `

+++++++++Outputs+++++++++ 

{
  "id" : 1546336381,
  "name" : "GenerateCMCACommand",
  "startTime" : "2024-01-24T15:26:43.091Z",
  "endTime" : "2024-01-24T15:26:52.499Z",
  "active" : false,
  "success" : true,
  "resultMessage" : "Successfully generated CMCA and enabled Auto-TLS",
  "children" : {
    "items" : [ ]
  }

    Connection #0 to host c1562-node1 left intact

