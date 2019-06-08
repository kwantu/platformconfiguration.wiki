[back to main page ...](https://github.com/kwantu/platformconfiguration/wiki/Configuration-builds-to-production)

# Configuration builds to production

The url to use is

```bash
http://kwantu9data.kwantu.net:8080/exist/rest/db/kwantu-resource/api/rest/publishCommunityConfiguration.xq?communityId=<communityId>&env=<environment parameter from the list below>
```

The list of 'env' parameters are:

* “DEV": Kwantu testing server (htps://kwantu.support)
* "PROD01": Kwantu live server (https://kwantu.me)
* "EPWPRS": Municipal Performer (https://municipalperformer.com)
* "TBI": Supporting Global Leaders,
* "EPWPRSDPW": EPWP production
* "DRDLRPROD": DRDLR production server
* "DRDLRTRAIN": DRDLR training server
