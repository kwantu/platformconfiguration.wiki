Created by Rob Worthington on Jan 23, 2017. Copied from Kwantu [wiki](http://w.kwantu.net/display/CON/Schemas) 2018-12-10.

**We currently operate three separate server environments, plus local development environments.**

|Environment|Purpose|URLS|Access|Config build|
|--|--|--|--|--|
|Staging|Config and development testing||Separate user accounts|N/A|
|Pre-production|Testing ahead of new builds using production identical environment|http://qa1.kwantu.support; http://qa2.kwantu.support; http://qa3.kwantu.support; http://qa4.kwantu.support; http://qa5.kwantu.support; http://kwantu4.kwantu.net|Same accounts as production|http://kwantu9data.kwantu.net:8080/exist/rest/db/kwantu-resource/api/rest/publishCommunityConfiguration.xq?communityId=be0a85ee-2841-4e91-92a0-6d82aa8cbd2a&env=uat|
|Production|Client operations|"http://offline.kwantu.net", "http://offline1.kwantu.net", "http://offline2.kwantu.net", "http://kusuma.kwantu.me", "http://manguang.kwantu.me", "http://cep.kwantu.me", "http://concern.kwantu.me", "http://fsdestea.kwantu.me", "http://fsagric.kwantu.me", "http://drldr.kwantu.me", "http://iucn.kwantu.me", "http://ntip.kwantu.me", "http://dpme.kwantu.me", "http://i4s.kwantu.me", "http://offline3.kwantu.net" "http://cep.kwantu.me", "http://cesc.kwantu.me", "http://concern.kwantu.me", "http://cwp.kwantu.me", "http://dpme.kwantu.me", "http://drldr.kwantu.me", "http://epwprs.kwantu.me", "http://fsagric.kwantu.me", "http://fsdestea.kwantu.me", "http://i4s.kwantu.me", "http://ijr.kwantu.me", "http://iucn.kwantu.me", "http://kusuma.kwantu.me", "http://manguang.kwantu.me", "http://ntip.kwantu.me", "http://tac.kwantu.me"|

http://kwantu9data.kwantu.net:8080/exist/rest/db/kwantu-resource/api/rest/publishCommunityConfiguration.xq?communityId=be0a85ee-2841-4e91-92a0-6d82aa8cbd2a&env=couchp03