# Introduction

Data Objects (DOs) are a way of defining planning or monitoring data in a standardised and re-usable way. DOs differ from other approaches to developing data standards in four key ways:

| Difference        | Explanation |
| ------------- |:-------------:|
| Independent micro-applications defined using a domain specific language | DOs are defined using a domain specific language, which ensures that data for different types of DOs are defined in the same way.  This means that different DOs related to different types of M&E or planning data will be defined in the same way.  The domain specific language also provides a standardised way of describing the way in which DO data can be viewed and edited.  This means that DOs are effectively micro-applications that enable users to view and edit the data they contain in a standard web browser or generic application.  DOs may also be transformed into other formats that enable them to be viewed and edited by other applications.  This avoids the need for duplicate work in different applications to implement view and edit models for data.|
| Rich business context | The context of the data is critical to understand the quality of the data and it’s relationships with other data.  DOs are designed to understand the full context related to the data, making it ‘self-aware’.  For example: (1) Hierarchies and sets can be used to describe the relationships between data fields in an DO.  This defines the context and the structure in one self-contained object. (2) Rules, help text, guidance and validations for each data field can be contained within the DO.  (3) Each DO may be linked to other DOs to describe a network or wider business area. (4) DOs may be defined in multiple languages, with the labels for fields, help text and validations included in the DO (5) The DO includes a schema to validate the quality of the data published against the definition.  (6) Data models that define the specific fields required and (7) DOs can include evidence (for example a photo, URL or document) that provides proof that an activity was completed for audit purposes. |
| [Standard data envelope](https://github.com/kwantu/platformconfiguration/wiki/Standard-data-envelope) | Each SDO includes a standard data envelope.  This provides metadata to assist with exception and status reporting.  This includes: (1) Who created the data and when? (2) Who last updated the data and when? (3) Longitude and latitude coordinates for the data (4) A globally unique ID for the data (5) Tags that code the data by pre-defined taxonomies (6) Is the SDO reported in an ad-hoc manner or periodically? (7) Is this part of a series or the final data in a series? (8) Which other SDO instances is this linked to? |
| Offline first architecture | DOs store data in JSON files, which can be synchronised between a client device and a server. This approach enables data to be collected offline and synchronised as and when Internet is available |

# Creating data objects

Each DO is defined using an [XML configuration file](https://github.com/kwantu/platformconfiguration/wiki/Data-object-configuration-file).  This document describes the rules, data models, schemas, language, dependencies and references of the SDO.  It also has a generic description of the view, edit and list models.  

# Transforming data objects

Once a data object configuration file has been created, it is then transformed to create the following files:

* Data model (JSON)
* View model (JavaScript)
* View (HTML and CSS)

Configuration files are transformed by making a call to the transformer service.  This saves the data and view models into the config bucket on the server.  More on transforming data objects.

# Referencing data objects

Once transformed, data objects must then be referenced in the app configuration file for the app (or apps) in which they will be used.  They must also be referenced in the workflow configuration file for the sub process and step(s) in which they will be accessed.

# Data object instances

As the workflow is instantiated, a new instance of the data object (or data objects) in that workflow processes are created.  The data associated with that data object instance is saved in the data object instance file.  As other users interact with the data object through subsequent workflow steps, additional sequences of the same data object instance are created.

# Updating and versioning data objects

Once you have created a data object and started using it to store data, you may need to make changes.  Data objects may be versioned as you make updates.  This separates the data entered by version to avoid in-consistencies.

# How to guides

* [How to configure searches in data objects](http://w.kwantu.net/display/CON/How+to+configure+searches+in+data+objects)
* [How to validate a field as a URL](http://w.kwantu.net/display/CON/How+to+validate+a+field+as+a+URL)
* [How to calculate the total for values in a column](http://w.kwantu.net/display/CON/How+to+calculate+the+total+for+values+in+a+column)
* [How to validate a field as a South African ID number](http://w.kwantu.net/display/CON/How+to+validate+a+field+as+a+South+African+ID+number)
* [How to configure the file upload and photo widget](http://w.kwantu.net/display/CON/How+to+configure+the+file+upload+and+photo+widget)
* [How to validate that the end date is after the start date](http://w.kwantu.net/display/CON/How+to+validate+that+the+end+date+is+after+the+start+date)
* [How to calculate a value from another form](http://w.kwantu.net/display/CON/How+to+calculate+a+value+from+another+form)
* [How to validate that one number is less than another number](http://w.kwantu.net/display/CON/How+to+configure+a+form+with+validate%2C+save+as+draft+and+save)
* [How to configure a form with validate, save as draft and save](http://w.kwantu.net/pages/viewpage.action?pageId=9011331)
* [How to validate South African bank account numbers](http://w.kwantu.net/pages/viewpage.action?pageId=9011331)
* [How to configure a repeat with zero rows](http://w.kwantu.net/display/CON/How+to+configure+a+repeat+with+zero+rows)
* [How to push a single data object to production](http://w.kwantu.net/display/CON/How+to+push+a+single+data+object+to+production)
* [How to configure a form without an accordion](http://w.kwantu.net/display/CON/How+to+configure+a+form+without+an+accordion)
* [How to follow naming conventions for element IDs](http://w.kwantu.net/display/CON/How+to+follow+naming+conventions+for+element+IDs)
