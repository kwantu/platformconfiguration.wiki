User management on the mobile application is managed centrally from BetterData. One user logs in to the mobile application it looks for all the communities where user has access to community and has accessControl property set to user’s role inside applicationConfiguration.

<img width="269" alt="image" src="https://github.com/user-attachments/assets/aa28b323-7c43-42ae-9c8d-9516b2238725" />


Kwantu Mobile application lists all the applications on a page called ApplicationSelector page.


<img width="321" alt="image" src="https://github.com/user-attachments/assets/b343d39e-3331-4cc0-a7f7-162f24df9a21" />

Once you click on the application item in the list it opens a specific page defined under applicationConfiguration layoutV2 property.
"layoutV2": "dashboard:BEEI:1:landing:layout"

<img width="439" alt="image" src="https://github.com/user-attachments/assets/dc134e4e-0a01-4377-8ef9-96f3f20fd8b2" />

There is standard structure of these files.


```
{
  "_id": "dashboard:BEEI:1:landing:layout",
  "_rev": "3-cdc79775db5187395585f387ba55ccfa",
  "filtersData": [],
  "migrationId": "14-16133b0d1c8f54795da25a0119e25ea9",
  "applicationId": "5b8aa9fd-709c-4d20-b48a-c65c3135d932:1",
  "context": "application",
  "communityName": "BEEI",
  "categoryToShow": "",
  "displayTitle": "Schools Application",
  "filterCount": "",
  "title": "BEEI",
  "type": "dashboard",
  "adoptions": [],
  "templateArray": [
    {
      "width": 12,
      "height": 2,
      "x": 0,
      "y": 0,
      "customDataObject": {
        "config": {
          "contentRole": {
            "filter": "#APPLICATION_ID",
            "type": "subprofile",
            "targetPageUUID": "dashboard:BEEI:1:Schools_Details:layout"
          }
        },
        "widget": "dataList",
        "title": "User data"
      },
      "id": "node97892"
    }
  ]
}
```

tempateArray holds all the components of the page. components are independent renderable units rendered on page from top to bottom layout. tempateArray is an array structure.

There are multiple supported components under templateArray and each component are identified by its "widget" property. There could be subtypes as well.

There are initially few widgets implemented 

- **dataList**
  - profileListing
  - subprofileListing
  - newInstanceListing
  - contentRole
  - favourites
  - participants

- **card**
- **kul-react-sdo**
- **process-view**
- **task-dashboard**
- **global-search**

