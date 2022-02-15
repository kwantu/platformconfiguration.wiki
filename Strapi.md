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

## Creating a Blog

### Circular lists

To create a blog you will need to start by creating the circular components. You will need one Circularlist component. This is the component that is the container on your page that will display several objects. These objects will be the Circular components. These come in several types: pdf, word, image, txt and blog. The first 4 types require you to upload a document of that type. The CircularList knows what Circular components to display based on a filterkey. It is required that the filterkeys match.

| Component Name | Description | Linked Components |
| ----------- | ----------- | ----------- |
| CircularLists | The component that displays several items. | Page |
| Circular | This is the main content component for your list. Here you will either upload a file to open when this item is selected from the list or it will take the user to a webpage that will display the content of this component. |  |

| Field | Explanation |
| ----------- | ----------- |
| Page | If you are creating a blog then this field will link your items to a certain page. You will use this to link your blog template page. |
| ItemsOnPage |  This dictates how many items the list will display on the page at once. |
| FilterKey | This is the key that links the CircularList to the Circulars |
| Tags |  These are tags to help users find similar files |
| Type | This defines the type of item this circular is. Either an uploaded file or a blog. |
| Document | This is where you upload the file you need depending on the type you picked |
| Category | This is similar to tags. The categories will display in a selection box to help users narrow down their search |
| Text | This component is needed for creating a blog. Each textbox will correspond to a blogText component in your blog template |
| Image | This component is needed for creating a blog. Each textbox will correspond to a blogImage component in your blog template  |
| video | This component is needed for creating a blog. Each textbox will correspond to a blogVideo component in your blog template |
| videoType | This defines what platform the video is from. Either YouTube or Wistia. |

### Blog Objects
If you aren’t using the blog type then the above components are all you need to create. However, if you are then you need to create a page to be a template for your blog. This page will consist of the blog components that are blogText, blogImage and blogVideo. These objects simply point to which field in the Circular to use. A blogText component with the field text = text1 will point at text1 in the Circular component. 

So simply create the blog components you need for your blog. For example, 2 blogText and 1 blogImage. Then create a new page. Add the blog components you created in the layout you want. Then make sure you link your CircularList to this page and you are done!

| Component Name | Description |
| ----------- | ----------- |
| Blogtexts | This component is used to link to the text fields inside a circular component |
| BlogImage | This component is used to link to the images inside a circular component |
| blogVideo | This component is used to link to the video fields inside a circular component |

## Creating Dashboards

To use any of the dashboard components in strapi you must first create the dashboards and nodes you need in betterdata. These will provide you with dashboard and node Ids that will be used in strapi.

### Filters
The filter component is used to narrow the data used by dashboards. You need to have a dashboard on betterdata with filters set-up. You then use the dashboard Id in the component to have a working filter.
### KPIS
KPIs are the simplest form of dashboard. They only require kpis to be created in betterdata then take the dashboard Id and node Id from betterdata
### Trees and Searches
To create a Tree dashboard you require 2 different components and 2 pages. You need both the Tree component and search component. One page will contain the tree and the other page will contain the search. It is important that you link the search component with the page that will contain the tree. The Tree component will only work on communities that have the navigation bar included in the app. This is because the tree will display the navigation bar and then when you click a profile within the navigation bar you will open the page with the search that displays the data of that profile.

| Component Name | Description | Linked Components |
| ----------- | ----------- | ----------- |
| Trees | This component links to the search and displays a navbar based on the dashboard the Search component uses |  |
| Searches | This component takes a dashboardId and a nodeId. The nodeId for this component should be a node with the profileList widget. | Pages |

### Elastic
There are several elastic components. Adding these works the same as adding kpis. Create a dashboard on betterdata with all the elastic components that you require. Then simply take the dashboardId and nodeId required for each component. 

| Component Name | Description | Linked Components |
| ----------- | ----------- | ----------- |
| Elasitccharts | Renders a chart, such as a bar/line/pie chart from betterdata. |  |
| Elasticcrosstables | Renders a crosstable from betterdata |  |
| Elasticgrids | Renders a grid from betterdata. fieldCode and fieldLabel refers to the clickable field of the grid. You must provide a page for the grid to link to. When you click the field in the grid it will open the selected page. You can use this to show a more detailed breakdown of a profile. | page |
| Elasticheatmaps | Renders a heatmap from betterdata. |  |
| Elastickpis | Renders a kpi from betterdata |  |
| Elasticqueries |  |  |
