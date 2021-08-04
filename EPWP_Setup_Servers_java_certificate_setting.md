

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
```