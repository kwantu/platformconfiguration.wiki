Created by Rob Worthington, last modified on Nov 09, 2017. Copied from the Kwantu [wiki](http://w.kwantu.net/display/CON/Syncronisation+problems) to Github 2018-12-10.

**This page assists you to resolve Synchronisation problems** between: (the local client; and the server/s to which it makes requests & from which it receives responses.

**1. Check if your network has a setting that blocks the sync gateway**
To test this click each of the following links.  You should see a confirmation message appear in your browser.  if you see an error message there may be a network issue.
http://couchp03.kwantu.net:8002/
http://couchp03.kwantu.net:8002/kwantu_apps/_session

**2. Check if you have the latest build ID**
Build : ad4292c

**3. Check the network tab in your browser**
Chrome has a built in tool to see which requests your browser is making and if the server is responding.  See the screenshots below for how to open it.  Once open, refresh your page.  You should now see a list of requests being made.  If they are being: (made and responded to), then the data is downloading.  If it not, then either of the following are true: 
* The local Internet is not working; 
* The server is blocked from responding; or 
* There is a problem on the server.

[Screen shot. Fig 1.](https://drive.google.com/open?id=1pnJrHGPqIgCkbSU36XMBFDVkqIZBSDmc)

[Screen shot. Fig 2.](https://drive.google.com/open?id=1niHvC4GlGHpsA5IxYngPDQaBICynLZO-)

[Screen shot. Fig 3.](https://drive.google.com/open?id=1EyLB6l9EQ5VV8-a-jewakkaPAQUGYyQF)

**4. Check which Pouch SDOs (self-aware **Data Objects**) are available on local**
To be run on console of browser 
```javascript
PouchDB.allDbs().then(function (dbs) {for (var d = 0; d < dbs.length; d++) {PouchDB(dbs[d]).info().then(function(i){console.log(JSON.stringify(i))});}})
```
This will give list of databases running on local and its overview

**5. Check DNS**
Some URLs may be cached on their ISP
Use ping test and see response time

**6. Clear browser databases**
Paste the following script into the console to clear your local databases
Example code 
 Expand source

**7. Check if the local databases are deleted**
The following script will check if all the databases have been deleted and will show any that exist and their size.
Code example 
 Expand source

