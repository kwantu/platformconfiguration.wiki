

```
declare variable $server:MAIL_DEBUG as xs:string := "false";
declare variable $server:MAIL_SMTP_STARTTTLS_ENABLE as xs:string := "true";
declare variable $server:MAIL_SMTP_SSL_ENABLE as xs:string := "false";
declare variable $server:MAIL_SMTP_AUTH as xs:string := "true";
declare variable $server:MAIL_SMTP_PORT as xs:string := "465";
declare variable $server:MAIL_SMTP_HOST as xs:string := "DPWSITAEXC03";
declare variable $server:MAIL_FROM_DEFAULT := "No-Reply@dpw.gov.za";
declare variable $server:MAIL_SMTP_USER as xs:string := "ndpw\No-Reply";
declare variable $server:MAIL_SMTP_PASSWORD as xs:string := "pass@123";
declare variable $server:MAIL_BLOCK_XSD := "/db/kwantu-resource/schemas/emailBlock.xsd";

## path to the certificate store

cd /etc/pki/ca-trust/extracted/java/cacerts

  935  ./keytool
  936  keytool -importcert -help
  937  ./keytool -importcert -help
  938  ./keytool -keystore  ../lib/security/cacerts -file /tmp/CertNetefatsa.cer
  939  ./keytool -importcert -keystore  ../lib/security/cacerts -file /tmp/CertNetefatsa.cer
  940  /opt/stop_exist.sh
  941  ps -ef | grep exist
  942  /opt/start_exist.sh
  943  ping 10.131.229.159
  944  ifconfig
  945  history
  946   ./keytool
  947   ./keytool -list ../lib/security/cacerts
  948   ./keytool -list  -keystore ../lib/security/cacerts
  949  history
  950  ./keytool -importcert -keystore  ../lib/security/cacerts -file /tmp/Netefatsa.pfx
  951   ./keytool
  952   ./keytool -delete
  953   ./keytool -delete -help
  954   ./keytool -delete -alias <mykey>
  955   ./keytool -delete -alias mykey
  956   ./keytool -delete -alias mykey -keystore  ../lib/security/cacerts
  957  ./keytool -importcert -keystore  ../lib/security/cacerts -file /tmp/Netefatsa.pfx
  958  pwd
  959  cd /tmp
  960  openssl pkcs12 -in /tmp/Netefatsa.pfx -out /tmp/Netefatsa.pem
  961  ll
  962  cd /usr/local/javaFiles/jdk1.8.0_161/jre/bin
  963  ./keytool -importcert -keystore  ../lib/security/cacerts -file /tmp/Netefatsa.pem
  964  cd /tmp
  965  openssl pkcs12 -in /tmp/Netefatsa.pfx -out /tmp/Netefatsa.pem  -nodes
  966  cd /usr/local/javaFiles/jdk1.8.0_161/jre/bin
  967  ./keytool -importcert -keystore  ../lib/security/cacerts -file /tmp/Netefatsa.pem
  968  cd /tmp
  969  openssl pkcs12 -in Netefatsa.pfx -out Netefatsa.crt  -nodes
  970  ll
  971  vim Netefatsa.crt
  972  vim Netefatsa.key
  973  vim Netefatsa.crt
  974  mv Netefatsa.crt Netefatsa.pem
  975  cd /usr/local/javaFiles/jdk1.8.0_161/jre/bin
  976  ./keytool -importcert -keystore  ../lib/security/cacerts -file /tmp/Netefatsa.pem
  977  /opt/stop_exist.sh
  978  /opt/start_exist.sh
  979  cd /home/willem/
  980  ll
 

  887  telnet
  888  yum install telnet
  889  ps -ef | grep mail
  890  echo "Subject: hello" | sendmail test@example.com
  891  sendmail tediso.mafike@dalrrd.gov.za < mail.txt
  892  vim /etc/yum.conf
  893  yum install telnet
  894  ps -ef | grep yum
  895  kill -9 15739 17986
  896  yum install telnet
  897  telnet
  898  telnet 155.240.96.185 smtp
  899  telnet localhost smtp
  900  Hey
  901  This is test email only
  902  Thanks
  903  .
  904  vim /etc/mail/sendmail.mc
  905  java --version
  906  cd /usr/local/java
 
```