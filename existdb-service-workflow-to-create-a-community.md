## Rest service call to use
This service can be used to create a new community programmatically. The following is a post rest service:
```http
This is a POST rest service. The data block to be attached is an xml block described below.

https://<Exist hostname>/exist/rest/db/kwantu-resource/importAPICollection/import.xq?TYPE=COMMUNITY_WORKFLOW

where:
<Exist hostname> = Hostname and port if applicable where the exist service is running on.
for example: 

https://kwantu.support/exist/rest/db/kwantu-resource/importAPICollection/import.xq?TYPE=COMMUNITY_WORKFLOW

```

## Data block to use in the rest service call

```xml
<apiImport>
    <authentication username="GIZ" password="m33t1ngPl@c3">
        <apiRequest applicationId="1023" communityId="29000" 
            dateTime="2018-03-20T19:41:33.435+02:00" validDate="2018-03-20+02:00"
            processConfigId="profileRegistration" subProcessConfigId="spProfileRegistration">
            <sdos>
                <sdo seq="1" setId="appProfile" title="VP2">
                    <appProfile>
                        <Name>Violetpath3</Name>
                        <refNo>AV</refNo>
                        <description>This is appProfile SDO</description>
                    </appProfile>
                </sdo>
                <sdo seq="2" setId="Community" title="VP2">
                    <Community>
                        <upload>
                            <fileData></fileData>
                            <fileName>logo.png</fileName>
                            <mime>image/png</mime>
                            <uuid>4af3363a-25bc-11e8-b467-0ed5f89f718f</uuid>
                        </upload>
                        <typeOfDepartment>
                            <code>1</code>
                            <label>abc</label>
                        </typeOfDepartment>
                        <communityID></communityID>
                        <MunicipalityName>
                            <code>111</code>
                            <label>234</label>
                        </MunicipalityName>
                        <ContactName>9999</ContactName>
                        <phone>9911692111</phone>
                        <communityName>HCom</communityName>
                        <address>BBK</address>
                        <DefaultLanguage>
                            <code>en</code>
                            <label>English</label>
                        </DefaultLanguage>
                        <DistrictName>
                            <code>bbk</code>
                            <label>BARABANKI</label>
                        </DistrictName>
                        <ProvinceName>
                            <code>LKO</code>
                            <label>LUCKNOW</label>
                        </ProvinceName>
                        <email>hasan.abbas@violetpath.in</email>
                        <description>test bbbk 1 234 6676</description>
                    </Community>
                    <uploads>
                        <upload seq="1">
                            <fileData>...
Insert here the base64encoded string
...
                            </fileData>
                            <fileName>logo.png</fileName>
                            <mime>image/png</mime>
                            <uuid>4af3363a-25bc-11e8-b467-0ed5f89f718f</uuid>
                        </upload>
                    </uploads>
                </sdo>
            </sdos>
        </apiRequest>
    </authentication>
</apiImport>
```