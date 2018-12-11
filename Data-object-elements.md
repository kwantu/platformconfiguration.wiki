Elements are the building blocks of the DO data model. They hold the information regarding the type of data storage field that is created in the data model, its data type, its size, its user interface type, validations, any help associated, constraints etc.

![](https://github.com/kwantu/platformconfiguration/blob/master/dataobjectElements.png)

Each element has an id, and this is used to refer to the element in the layout section. So you define different elements within <elements> section in any order, but the order in which they are placed in layout under Step 8 will be displayed here on interface. However, in the XML data model, the order in which the elements are specified determines the order in the model. Typically, the id of the element is used to become the elements tag in the data model.

There are four basic types of element types:

* [elField](https://github.com/kwantu/platformconfiguration/wiki/elField)
* [elSelect](https://github.com/kwantu/platformconfiguration/wiki/elSelect)
* [elRepeat](https://github.com/kwantu/platformconfiguration/wiki/elRepeat)
* elUpload
