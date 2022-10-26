[back](https://github.com/kwantu/platformconfiguration/wiki)

# SEF Support Processes

## Process bank account validations

```
curl --location --request POST "http://127.0.0.1:5002/apicall/doBankValidation" --header "Content-Type: application/json" -d ' {"communityId": "sef-them-57c8a265-4467-47f3-82d9-72865c20b80d","participantUUID": "EPWPParticipant-03f50ae1-f12e-40c9-8ae1-57c5b1ed61ae","bankDetailsUUID": "EPWPParticipantBankDetails-5fdbae51-c847-48b2-fa29-2c58e7cfaaf6"}' >> curl.out

SELECT  -- p.`IDNUMBER`,p.`G_COMMUNITYID`, 
CONCAT('curl --location --request POST "http://127.0.0.1:5002/apicall/doBankValidation" --header "Content-Type: application/json" -d '' {"communityId": "',p.`G_COMMUNITYID`,'","participantUUID": "',p.`G_UUID`,'","bankDetailsUUID": "',b.`G_UUID`,'"}'' >> curl.out ')
FROM `ms_prt_participantdetails` p
JOIN `ms_prt_bankdetails` b ON b.`G_PROFILEUUID` = p.`G_PROFILEUUID`
WHERE p.`IDNUMBER` IN (SELECT `idnumber` FROM `payments`.`tranchedetails` WHERE trancheno = 33);
IN ('8805090176086',
'9607270343083',

SELECT  p.`IDNUMBER`,p.`G_COMMUNITYID`, 
	CONCAT('curl --location --request POST "http://127.0.0.1:5002/apicall/doBankValidation" --header "Content-Type: application/json" -d '' {"communityId": "',p.`G_COMMUNITYID`,'","participantUUID": "',p.`G_UUID`,'","bankDetailsUUID": "',b.`G_UUID`,'"}'' >> curl.out ')
FROM `ms_prt_participantdetails` p
JOIN `ms_prt_bankdetails` b ON b.`G_PROFILEUUID` = p.`G_PROFILEUUID`
WHERE -- b.`BANK` =  'Capitec'  and 
      IFNULL(b.`ISVALIDACCOUNT`,'null') = 'null' ;
--  and 
     b.`MESSAGEDESCRIPTION` = 'Transaction sent to the bank. Waiting for feedback'
ORDER BY p.`G_COMMUNITYID` DESC;
```

## Regenerate the UIF reports

```
SELECT CONCAT("curl http://localhost:5002/apicall/createUIFReportWorker?communityId=",communityId)
FROM community WHERE elasticCode = 'sef' AND communityid LIKE 'sef-%';
```

## Refresh all the reports on the UIF Month End Run
Note that this can only be done if the month end is completed and in complete status
```
curl http://localhost:8888/exist/restdb/kwantu-resource/_tools/refreshUIFReports.xq?communityId=xxxxxx&seq=n
```
