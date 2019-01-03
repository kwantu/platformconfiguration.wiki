Elements are the building blocks of the DO data model. They hold the information regarding the type of data storage field that is created in the data model, its data type, its size, its user interface type, validations, any help associated, constraints etc.
| **Data object elements** |
| -------------------- |
| ![](https://github.com/kwantu/platformconfiguration/blob/master/dataobjectElements.png)|

Each element has an id, which is used to refer to the element in the layout section. Different elements are defined within the <elements> section, in any order, but the order in which they are placed in the layout under Step 8, will be displayed here in the interface. However, in the **XML data model**, the order in which the elements are specified determines the order in the model. Typically, the id of the element is used to become the `<elements>` tag in the data model.

There are three basic element types:

* [elField](https://github.com/kwantu/platformconfiguration/wiki/elField)
* [elSelect](https://github.com/kwantu/platformconfiguration/wiki/elSelect)
* [elRepeat](https://github.com/kwantu/platformconfiguration/wiki/elRepeat)

# Data Types

The following is a list of the data types used in the platform.  The choice of the data type affects the validations and calculations that can be applied.  It also affects layout in reporting.

* `<xs:enumeration value="string"/>` 
* `<xs:enumeration value="integer"/>` 
* `<xs:enumeration value="float"/>` 
* `<xs:enumeration value="decimal"/>`
* `<xs:enumeration value="memo"/>` 
* `<xs:enumeration value="date"/>` 
* `<xs:enumeration value="dateTime"/>`
* `<xs:enumeration value="boolean"/>` 
* `<xs:enumeration value="number"/>`

# Data Formats

The following data formats are used.  This determine how to interpret the data correctly.  For example, dates may be formatted in different ways.  The same applies to currencies.

* `<xs:enumeration value="string"/>`
* `<xs:enumeration value="integer"/>`
* `<xs:enumeration value="float"/>`
* `<xs:enumeration value="email"/>`
* `<xs:enumeration value="URI"/>`
* `<xs:enumeration value="date"/>`
* `<xs:enumeration value="coordinateDMS"/>`
* `<xs:enumeration value="geoPoint"/>`
* `<xs:enumeration value="yesNo"/>`
* `<xs:enumeration value="boolean"/>`
* `<xs:enumeration value="text"/>`
* `<xs:enumeration value="html"/>`
* `<xs:enumeration value="richText"/>`
* `<xs:enumeration value="currency"/>`
* `<xs:enumeration value="#,##0"/>`
* `<xs:enumeration value="memo"/>`
* `<xs:enumeration value="Rmil #,##0.0"/>`
* `<xs:enumeration value="#,##0.00"/>`
* `<xs:enumeration value="R #,##0.00"/>`

# Widgets

The element types above may be used to render many user interface element displays. The table below shows the user interface widgets and their required data object element types.

| #  | Type         | Widget  | Notes  |
| -: |:-------------| :-----|:-----|
|  1 | `elField`  | `link` |Displays a hyperlink |
|  2 | `elField`  | `textbox` |Normal text box |
|  3 | `elField`  | `textarea` |Memo area |
|  4 | `elField`  | `richbox` |Rich text area | <rob>
|  5 | `elUpload`  | `fileUpload` |Displays a file upload link or photo button |
|  6 | `elField`  | `checkbox` |Checkbox |
|  7 | `elField`  | `datePicker` |Date chooser |
|  8 | `elField`, `elUpload`, `elSelect`  | `label` |Label |
|  9 | `elField`  | `richlabel` |Rich text label | <rob>
| 10 | `elSelect` | `combobox` |Drop down combobox |
| 11 | `elField`  | `image` |Image |
| 12 | `elField`  | `video_edit` |Video object | <rob>
| 13 | `elField`  | `video_object` |Video object | <rob>
| 14 | `elField`  | `preview` |Document preview |
| 15 | `elField`  | `iframe` |iframe | <rob>
| 16 | `elField`  | `radio` |Radio button |
| 17 | `elUpload` | `image` |Upload an image file |
| 18 | `elUpload` | `download` |Download a previously uploaded image or file |
| 19 | `elUpload` | `upload` |Upload a file |
| 20 | `elUpload` | `preview` |Preview a previously uploaded image or file |
| 21 | `elUpload` | `camera` |Upload an image file directly from the camera |


# Validations

Possible cases for type attribute in the validation tag are below. Each case has different datatype requirement.

| #  | Type           | Data type  | Value  |
| -: |:-------------| :-----|:-----|
| 1 | required | boolean |BOOLEAN |
| 2 | eq  | string |ANY STRING |
| 3 | ge | number |ANY NUMBER |
| 4 | le | number |ANY NUMBER |
| 5 | minLength | number |ANY NUMBER |
| 6 | maxLength | number |ANY NUMBER |
| 7 | email | | |
| 8 | pattern | ||
| 9 | ne | string |ANY STRING |
| 10 | date | date | |
| 11 | number | boolean |BOOLEAN |
| 12 | dateLessThan | date |DATE |
| 13 | dateGreaterThan | date |DATE|
| 14 | dateLessThanEqualTo | date |DATE |
| 15 | dateGreaterThanEqualTo | date |DATE |
| 16 | dateLessThanCurrent | | |
| 17 | dateGreaterThanCurrent | ||
| 18 | dateLessThanEqualToCurrent | ||
| 19 | dateGreaterThanEqualToCurrent | ||

# Calculations

See https://docs.google.com/document/d/1_-czXKjBnixFUOksBhn2w7uUXE1D1BERZMMdGQo8OGI/edit?ts=5c13690d#heading=h.nyoir32r967q