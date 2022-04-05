[back](https://github.com/kwantu/platformconfiguration/wiki/)

# Strapi configuration

The structure of configuring a website is to follow the sequence of steps:
1. component: build the components that will be on the page
2. page: define the page and link to components that will be on the page
3. menuitems: link the page to the menuitem that represents a link in the navigation
4. menubars: define the menubar and add the menuItem to a menu on the menuebar
5. header/footer: define the header and footer sections that will be used for the portal
6. community: define the community and link the header, footer and menubar to it.

## Key Components (Getting Started)
To set up a new website you will first need to start with community creation. The Community itself is a strapi component and it will require a couple other components to be created as well. To create the base of a functioning website you will need to create the following components.

_Current issue with the Menubar that requires an external service to be run when first created._

| Component Name | Description | Linked Components |
| ----------- | ----------- | ----------- |
| Communities | This is the first step required to build the website. | Header, Footer, Page |
| Headers | This is the very top of the website that will contain the navigation bar and a logo. You can also choose to include a login. This appears on every page | Menubar |
| Footer | This is the very bottom of the website that will contain information about contacts, copyright, external links to social media and other sites. This appears on every page | |
| Pages | This is the page component. Your website will be made up of multiple pages. These contain any number of the other components you would like. You can attach a layout to define where the components are placed on your page. | Layouts |
| MenuItems | For the menubar to work you need to create Menuitems first. This allows you to link a page to the Menubar. If you would like a page to be a child of another then you can select a parent for that page. This will create subheadings on the Menubar. | Pages |
| Menubar | This defines the navigation bar used in your header. Every page you want linked to your website must be selected in Menuitems. | Menuitems, Menubar |
| Layouts | This defines how many rows will make up your page and how many components can fit on each row. Add a new entry and select a row. Then choose the size of the columns. The width of each component is calculated as a ratio. So if you have: Column 1 = 6, Column 2 = 6 Then both columns would be the same size and take up half the page each. | |

Most fields in the above field are self-explanatory. Below are some fields that might not be.

| Field | Explanation |
| ----------- | ----------- |
| CommunityId | This is the Id that links this page with a community on betterdata |
| Basepath | This is the basepath of the url. https://staging.kwantu.net/portal/<basepath> |
| Parent | This defines whether the page for this menuitem is a child of another. This will put this page into a drop down under the parent item on the menubar. |

# Components

| Component Name | Description |
| ---------| --------- |
| Banner | A banner is a component that contains an adjustable number of slides. Each slide has an image, a text component and a button. |
| Bulletpointfeature | This component displays a list with a button at the bottom for the user to click at the bottom |
| Chart | This component displays a chart from betterdata |
| Contact |  |
| Contextsdo |  |
| Elasticchart | Displays an elastic chart from betterdata |
| Elasticcrosstab | Displays an elastic cross tab from betterdata |
| Elasticgrid | Displays an Elastic grid from betterdata |
| Elasticheatmap | Displays an Elastic heat map from betterdata |
| Elastickpi | Displays an Elastic kpi from betterdata |
| Displays an Elastic kpi from betterdata |  |
| Featureimages | Displays an image with text and a button. |
| Filters | Displays a filter that will filter nodes from the same dashboard. |
| Grid - reports |  |
| Heatmaps |  |
| Hubspotforms | Will display a hubspot form |
| KPIS |  |
| Lists |  |
| PageTitles | Will display a Title with the label you input |
| Paragraphs | Allows you to create a paragraph of text using markup (better to use a text_component as this can be created and edited on the page). |
| Payments |  |
| Permission |  |
| Role |  |
| SDOS |  |
| Sdomaps |  |
| Search |  |
| SingleImages |  |
| Singlesdomaps |  |
| Tables |  |
| Tabswithicons | Displays a tabbed container that can have any number of tabs that contains linkedText (you don’t have to add a url for each line of text) There are different types of tabs. singleImage, DoubleImage, TextTab, TextTabNoList. These are self explanatory. |
| Taxonomy |  |
| Trees |  |
| Team |  |
| Twocolumnsliimages |  |
| Users |  |
| Videos | Displays a video |

# How to guides

1. [How to configure a blog](https://github.com/kwantu/platformconfiguration/wiki/Strapi---How-to-configure-a-blog)
2. [How to configure a heat map](https://github.com/kwantu/platformconfiguration/wiki/Strapi---How-to-configure-a-heat-map)
3. [How to configure dashboards](https://github.com/kwantu/platformconfiguration/wiki/Strapi---How-to-configure-dashboards)