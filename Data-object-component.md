This page relates to the detailed description of the [data object configuration file](https://github.com/kwantu/platformconfiguration/wiki/Data-object-configuration-file). <br>

 **Note:** In this page, "XML element **tags**" and "XML element tag **attributes**" may be preceded with their (absolute or relative) PATH in order to provide orientation within the file structure. **For example: `.configuration`.`indicator`.`set`.`id`** is relative, becaue it begins with a **`.`** dot.

***

# Component
## Introduction
The `component` XML element tag contains the core definition of the data object. It consists of the following two major sections which are elaborated on further below: <br>  
[**A. The first**](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#define-the-data-data-object-uniquely) defines the data object identifier. This should be unique across all data objects used in all applications. <br>
[**B. The second**](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#data-object-detail) provides the details and business rules for the identified data objects. The image below shows the structure of the configuration section: <br>

| Fig. 1 Screenshot from xmlNotepad |
| :----------------------------- |
|![Screenshot document object configuration tag](https://github.com/kwantu/platformconfiguration/blob/master/Screenshot%20document%20object%20configuration%20element.PNG)| 
## A. Define the data data object uniquely
The identical "identification id" is specified in the following three places:
1. .`identification`.`id`="LevelofInfluence" 
1. .`configuration`.`indicator`.`id`="LevelofInfluence"
1. .`configuration`.`indicator`.`set`.`id`="LevelofInfluence" <br>
The natural language name for the data object is defined in 
*  `.identification`.`name`.`i18n`="Level of Influence" <br>
The rest of the attributes for these XML element tags present in the example data object configuration file will be deprecated. These also include `applicationId`,`baseComponentType`, `documentation`

**Example code 1:**
``` XML
<identification id="LevelofInfluence" applicationId="10002" baseComponentType="indicator">
    <name>
         <i18n xml:lang="">Kwantu Default Content</i18n>
    </name>
    <documentation>
        <i18n xml:lang="">Kwantu Default Content Indicator</i18n>
    </documentation>
</identification>
<configuration>
    <indicator id="LevelofInfluence">
          <set id="LevelofInfluence" currentVersion="1.5.0" devVersion="1.5.0">
      ...
    </indicator>
</configuration>
```

## B. Data object detail
The specification of the data object details take place in the following 5 sections:
1. [Version information section](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#1-version-information-section)
1. [Settings section](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#2-settings-section)
1. [uiLayouts section](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#3-uilayouts-section)
1. [Rules section](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#4-rules-section)
1. [Elements section](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#5-elements-section)

### 1. Version information section
This section will be deprecated. Only use the current example configuration file default values for the following tags: `versionInfo`,`publish`,`upgradeInformation`,`documentation`

### 2. Settings section

This section relates to all the tags under the `component.configuration.indicator.set.version.settings`<br>
This section defines the following three aspects of a data object:
* Heading name
* The "Privacy settings" tag, which isn't currently used and is a placeholder for future reference.
* The user interface templates which are relevant for this data object
* Unique key constraints.

These are shown in the following code **example**:

```XML
<settings>
    <heading>
        <i18n xml:lang="en">Business unit category</i18n>
    </heading>
    <privacy>...</privacy>
    <uiTemplates>
        <uiTemplate id="document_edit" name="Create/Edit View" mode="edit" uiLayoutId="edit">
            <uiDevice deviceType="Web"/>
            <uiDevice deviceType="Android"/>
        </uiTemplate>
        <uiTemplate id="document_read" name="View" mode="readonly" uiLayoutId="read">
            <uiDevice deviceType="Web"/>
            <uiDevice deviceType="Android"/>
        </uiTemplate>
    </uiTemplates>
    <constraints> <!--duplicate check codes -->
        <unique>
            <element id="practicalDefCode"/>
            <scope>community</scope>
        </unique>
    </constraints>
</settings>
```
**Define the heading:** <br>
`uiTemplate.heading`: This is a natural language heading for the data object. The **example** in is from the `<i18n>` xml element tag, which is the Kwantu platform standard for natural language text. The `xml:lang="en"` attribute is set to **en** which is for English. <br>
**Define user interface templates:** <br>
A user interface template becomes a view on the data object that can be called from the workflow. Multiple views can be defined, and a view can be differentiated between types of environment in which they will be rendered, such as between a web page and a mobile device. <br>
It is important to note that the uiTemplates defined here are specified in detail in the `uiLayouts` section covered in the next section. They are linked together by way of the value of `uiLayouts.uiLayoutId` key value.<br>
The `uiTemplates` tag contains one or more `uiTemplate` structures, that each defines a user interface layout, that will become a view when transformed and is rendered.<br>
Each `uiTemplate` has the following structure containing four(4) attributes (id, name, mode, uiLayoutId) and anynumber of <uiDevice> XML element tags.:
* `uiTemplate.id`: this is a unique id for this template in the data object, and is used by the transformer.
* `uiTemplate.name`: this describes the user interface template.
* `uiTemplate.mode`: this takes one of two values 'edit'/'readonly' and defines if data may be edited in this view.
* `uiTemplate.uiLayoutId`: this id links to the detailed user interface layout specifiation in the next section.
The <uiDevice> XML element tags have the following attributes:
* `uiTemplate.uiDevice.deviceType` which may refer to the following device types supported currently: ['Web','Android']
<br>

Any unique key constraints in the data may be defined when a data field has to comply with a unique constraint across all data instances of the data object in the community. The unique key constraints are defined as follows:
* `constraint.unique.element.id` which refers to an element id defined in the elements section
* `constraint.unique.scope` which currently may only be the value 'community' and defines the scope of the unique key

### 3. uiLayouts section
* This section relates to the previous **`uiTemplates` section**. It is linked through the key value of `.uiLayouts.uiLayout.Id` and of `.uiTemplates.uiTemplate.id` being identical. 
A user interface layout contains two parts: 
    * The "panel set"; and 
    * The "layout". <br>
Refer to the structure in **Example** code 3a below.

**Example code 3a:**
```XML
<uiLayouts>
	<uiLayout id="edit">
		<panelSet id="accCepFifteen">
                    ... (Refer to Example code 3b:)
		</panelSet>
		<layout id="buttonBar" orientation="horizontal" align="left">
                    ... (Refer to Example code 3c:)
		</layout>
	</uiLayout>
</uiLayouts>
```
The **panel set** consists of the following two XML element tags: 
* `.panelSet.panelType.panelType` - The possible types are: `accordion`, ``, ... <rob> ``; and 
* `.panelSet.panelType.panel` The panel has some `.panelSet.panelType.panel.display` controls like: `.panelSet.panelType.panel.display.show` to control visibility and a `.panelSet.panelType.panel.display.label` to identify it for the user from the user interface point of view;  and a `.panelSet.panelType.panel.display.layout` which lists the element `.panelSet.panelType.panel.display.layout.ref` **id** of each `element` that is linked to this panel.

**Panel set** - **Example code 3b:**
```XML
<panelSet id="accCepFifteen">
	<panelType>
		<accordion>
			<requireOpenedPane>false</requireOpenedPane>
			<selectedIndex>0</selectedIndex>
		</accordion>
	</panelType>
	<panel id="panel1">
		<display show="true">
			<label>
				<i18n xml:lang="en">Level of influence details</i18n>
			</label>
		</display>
		<layout id="vbPanel2" orientation="vertical">
			<element ref="hasInfluencedSolutions"/>
			<element ref="uploadDocs"/>
		</layout>
	</panel>
</panelSet>
```
The `uiLayouts` XML element tags are described as follows:
* `uiLayouts.uiLayout.id` The `id` is a unique identifier of a specific user interface layout.
* `uiLayouts.uiLayout.panelSet.id` The `id` is a unique identifier of a panel set.
* `uiLayouts.uiLayout.panelSet.panelType.accordion.requireOpenedPane` This tag optionally forces the user to open the pane and has possible values of (`true` or `false`).
* `uiLayouts.uiLayout.panelSet.panelType.accordion.selectedIndex` This is the default index number for the panel set. There can be several indexes on the data object but only one can be associated with this panel.
* `uiLayouts.uiLayout.panelSet.panel.id` The `id` is a unique identifier of a specific panel in a user interface layout.
* `uiLayouts.uiLayout.panelSet.panel.layout.button.label.i18n.#text` - This is a natural language label for the button. The example is: "Save and close".



**Lay out** - **Example code 3c:**
```XML
<layout id="buttonBar" orientation="horizontal" align="left">
	<button id="saveButton" type="app.save" assignName="$root" style="prominent">
		<label>
			<i18n xml:lang="en">Save and close</i18n>
		</label>
	</button>
	<button id="validateButton" type="app.validateForm" assignName="$root" style="normal">
		<label>
			<i18n xml:lang="en">✓ Check form validations</i18n>
		</label>
	</button>
	<button id="saveAsDraft" type="app.saveAsDraft" assignName="$root" style="normal">
		<label>
			<i18n xml:lang="en">Save as draft</i18n>
		</label>
	</button>
</layout>
```
The second part of the "user interface layout" section is the `layout` XML element tag, which contains widgets like the three `button`s in the **example**. The possible set of widgets is: (`button`, `...`, `...`,`...`, `...` , `...`) <rob> <br>
`.uiLayouts.uiLayout.layout.button` has the following attributes:
* `.layout.button.id` which is a unique  identifier;
* `.layout.button.type` equals one of the following possibilities: ("app.save", "app.validateForm", "app.saveAsDraft"); and
* `.layout.button.style`  equals one of the following possibilities: ("prominent", "normal")

### 4. Rules section
The absolute PATH to the `rules` section in the data object config file is as follows: <br> `entry.content.kwantu:sequence.kwantu:data.component.configuration.indicator.set.version.rules`. <br>
The Rules section contains a list of actionable user interface events. Each rule has the following attributes and sub-tags: 
* `.rules.rule.id` is an attribute of this tag which must contain a unique identifier within the DO configuration file for this rule and may have the following possible example values: ( `saveModel`, `closeForm`, `updateTitle`).  

* There is a second an attribute of this tag .rules.rule.event, which may have the possible example values of ( `onClick` and `onSave`); and 
* Also a nested sub-tag called `.rules.rule.action` which may have the values of: (`saveModel`, `closeForm`, `updateTitle` ).


**Example code 4:**
```XML
<rules>
	<rule id="saveModel" event="onClick">
		<action>saveModel</action>
	</rule>
	<rule id="closeForm" event="onClick">
		<action>closeForm</action>
	</rule>
	<rule id="updateTitle" event="onSave">
		<action>updateTitle</action>
		<updates>
			<update source="/hasInfluencedSolutions" target="atom:title"/>
		</updates>
	</rule>
</rules>
```

### 5. Elements section
The **User interface elements** section mirrors the MVC (model view controller) concept of other development platforms. Refer to the abstract concept of `elements` in the "application screen layout" of the [Kwantu platform SDO view model](https://github.com/kwantu/platformconfiguration/wiki/Kwantu-platform-SDO-view-model) page.

The absolute PATH to the `elements` section in the data object config file is as follows: <br> 

`entry.content.kwantu:sequence.kwantu:data.component.configuration.indicator.set.version.elements`. <br>

**Elements structure** - **Example code 5a:**
```XML
<elements>
	<elField id="nameOfInfluence">
		...
	</elField>
	<elSelect id="levelOfInfluenceDetails">
		...
	</elSelect>
        <elUpload id="uploadDocs">
		...
	</elUpload>
</elements>
```

The Elements section contains any number of `element` XML tags, each of which is made up in turn of any number of user interface widgets identified from the following list of XML element tags: 
1. **`elField`** : Provides control over the basic view of a field which is mapped to the data object.
1. **`elSelect`** : Provides an extension of the basic field view, providing a link to a list from which the user can pick an entry. 
1. **`elUpload`** : Provides a variation of the basic field which allows files to be uploaded into the data object.
1. **`elRepeat`** : Provides a container for a grid of rows and columns of cells including (header and footer) rows of cells, plus the possibility to be (horizontally or vertically) orientated, and for each cell to be a field of one of the preceding three types. This is a complicated control and formerly had its own [page](https://github.com/kwantu/platformconfiguration/wiki/elRepeat)  which was merged into this page.  The elRepeat is a far more complicated control than the preceding three controls, which manages the definition of a grid of fields (as defined by the previous three controls), with rows, columns, a header and footer row. This element is the "**table control functionality**" of the user interface.


***

### 6. Element building blocks
Each element from the list above, contains (or is made up of) reusable blocks called "element blocks", to coin a phrase.  These blocks are described in the following paragraphs: (6.1 `displays`, 6.2 `data`, 6.3 `fieldData`, 6.4 `validations`, 6.5 `help` )<br> 

**6.1) User interface displays**<br>
A vital concept to understand is the link between a specific `uiLayout` and a user interface `display`. This link is implemented by making the value of the `.displays.display.mode` attribute identical to the relevant `.uiLayouts.uiLayout.id` to which it links. (note: The `mode` attribute is poorly named. It should actually be called `uiLayoutId`, because that is what its value refers to. [2018-01-03]) <br>
The following code snippet shows the structure of the display element block:
**Example code 6**
```XML
<displays>
    <display show="true" mode="edit" widget="combobox">
        <label show="true">
            <i18n xml:lang="en">To what extent do you feel you have  influence over solutions to issues identified in your community?</i18n>
        </label>
        <showIf operator="Equal" value="Other" datatype="string">
            <Element ElementID="idOfTheOtherField"/>
        </showIf>
        <showIf operator="Equal" value="yetOther" datatype="string" join="or">
            <Element ElementID="idOfTheOtherField"/>
        </showIf>
        <style width="60%"/>
    </display>
</displays>
```
**displays** is the container containing as many display element blocks as there are uiLayout templates defined.<br> 
**display** is the set of attributes and tags that manages the way the element is displayed or rendered in the specific view. The display tag contains the following attributes:
* **`show`** can take a value of true/false and determines if the element should display at all in the uiLayout.
* **`mode`** contains the reference to the uiLayout in which it will render. (see above ....)
* **`widget`** defines the display widget that will be used in the uiLayout to render the element. A comprehensive list of widgets available for different elements are presented below. [**widget**](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#widgets)
* **`label`** is the block that contains the natural language text of the label of the element. 
    * **`show`** is the attribute to control whether the label should render, or only the data element. If the show is set to false, the label will not render.
    * **`i18n`** is the tag for the label in a specific language. and data part and the label renders in the selected language. Multiple language labels may be defined.
    * **xml:lang="en"** this attribute specifies the language. The value `"en"` is the ISO 639-1 code for English.     
* **`showIf`** - The `showIf` tag allows for a conditional rendering of the element as a whole determined by a logical condition based on the value of another field. If the `showIf` tag is present, the user interface logic looks to the `showIf` conditional XML tag node set, which evaluates to true or false. If the condition evaluates to true, then the field displays in the user interface, otherwise it does not. The conditionality is defined by the folliwing attributes and tags:
    * **`operator`** is an attribute with possible values of: (`"Equal"`, `"GreaterThan"`, `"GreaterThanOrEqual"`, `"LessThan"`, `"LessThanOrEqual"`, `"MaxLength`", `"NotEqual"`, `"NotNull"`, `"Required"`, `"UniqueInColumn"`, `"UniqueInDomain"`).  
    * The **`value`** attribute contains the value to which the contents of the other field must be compared.
    * The **`Element`** tag contains the identity of the other field in the component to be compared, by specifying the value of that field's identity in the **`ElementID`** attribute value. In the example code the id of the other field is `"idOfTheOtherField"`.
    * The **`join`** attribute can have values of **`"or"`** / **`"and"`** and can be used in subsequent repeating `showIf` tags beneath each other. In this case, each `showIf` tag is evaluated in turn and the true/false result of each, is linked together with a logical of the `join` value. This produces something like: `showIf` or `showIf` or `showIf` ... , meaning that if any one of the `showIf`s is true, the evaluation stops and the display remains on.
* **`style`** is a tag with the `width` attribute
    * **`width`** attribute specifying a value as a "00%" of the panel that the display element may occupy. 


### Widgets

The element types above may be used to render many user interface element displays. The table below shows the user interface widgets and which data object element types may contain them.

| #  | Type         | Widget  | Notes  |
| -: |:-------------| :-----|:-----|
|  1 | `elField`  | `link` |Displays a hyperlink |
|  2 | `elField`  | `textbox` |Normal text box |
|  3 | `elField`  | `textarea` |Memo area |
|  4 | `elField`  | `richbox` |Rich text area | <rob>
|  5 | `elUpload`  | `fileUpload` |Displays a file upload link or photo button |
|  6 | `elField`  | `checkbox` |Checkbox |
|  7 | `elField`  | `datePicker` |Date chooser |
|  8 | `elField`, <br> `elUpload`, <br> `elSelect`  | `label` |A natural language text label |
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



**6.2) Data references**
* The **`data`** tab only appears in the following two element type XML tab node sets and the structure in each is different from the other: 
    * `ElField` Refer to the element type [`ElField`]()
    * `elSelect` Refer to the element type [`elSelect`]()

Move this section into the element type description.
* **`data`** Consists of `id` references pointing to (`taxonomy`s and `subElements`). This is the mechanism by which they are defined in one place and reused in multiple other configurations. The  `elField` element is the only element that contains "**Data references**" and this paragraph `elField`. No other element has a `data` references "element block". Data references are indirect pointer-links to data in stored in the database.
```XML
<data>
    <taxonomy id="ExtentOfInfluence" ref="ExtentOfInfluence" name="ExtentOfInfluence" baseExpr="TaxonomyItems/Item" sortExpr="Name/Int[@xml:lang = 'en']">
        <codePath name="code">@Code</codePath>
        <labelPath name="label">Name/Int[@xml:lang = 'en']</labelPath>
    </taxonomy>
    <subElements>
        <assignSubElement id="code" dataType="string" sourcePath="code"/>
        <assignSubElement id="label" dataType="string" sourcePath="label"/>
    </subElements>
</data>
```

**6.3) Field level meta data** 
* **`fieldData`** is the mechanism by which the field is typed.
```XML
<fieldData dataType="string" dataFormat="text" index="true">
    <default>
        <value>Active</value>
    </default>
</fieldData>
```
Discuss:
* Default value
* Index

| Table of data type attribute values: | | Table of data format attribute values: |
| :----------------------------------: |-| -------------------------------------: |
| **`dataType`**                       | | **`dataFormat`**                       |
| "string"                             | |"string"                                |
| "integer"                            | |"integer"                               |
| "float"                              | |"float"                                 |
| "decimal"                            | |"email"                                 |
| "memo"                               | |"URI"                                   |
| "date"                               | |"date"                                  |
| "dateTime"                           | |"coordinateDMS"                         |
| "boolean"                            | |"geoPoint"                              |
| "number"                             | |"yesNo"                                 |
| "element"                            | |"boolean"                               |
| "currency"                           | |"text"                                  |
|                                      | |"html"                                  |
|                                      | |"richText"                              |
|                                      | |"currency"                              |
|                                      | |"#,##0"                                 |
|                                      | |"memo"                                  |
|                                      | |"Rmil #,##0.0"                          |
|                                      | |"#,##0.00"                              |
|                                      | |"R #,##0.00"                            |

**6.4) Field level validation**
* **`validations`** are sequentially ordered constraints imposed on the input data of a field. There can be any number of `validation` tags. They can be `simple` or`complex` <rob>. The `simple` tag has the following three attributes:
    * `type` has possible values of ("required", "...") <rob>
    * `dataType` has possible values of ("boolean", "...") <rob>
    * `value` has possible values of ("true", "false","NUMERIC","string","blob" "...") <rob>
    * <rob>. An example follows:
```XML
<validation seq="1">
    <simple type="required" dataType="boolean" value="true"/>
    <errorMessage>
        <i18n xml:lang="en">This field is required</i18n>
    </errorMessage>
</validation>
```

6.5) **Field level help**
**`help`** presents on the user interface as a link to a help text specific to the element. It is multi language enabled, and the browser will select the correct language if available.

* The **`show`** attribute have possible values of: ("true" or "false"). If it is false the help link does not appear.
* **`i18n`** is the natural language help text.
    * **`xml:lang`** is natural language code attribute following the i18n standard which is selected by the browser as appropriate depending on the browser language settings.

```XML
<help show="true">
        <i18n xml:lang="en">Please select an option</i18n>
</help>
```


***

### 7. Element field

Refer to the [**`elField`**](https://github.com/kwantu/platformconfiguration/wiki/elField) page.

***
 
### 8. Element select

The select element is a field into which a user can capture data from the screen, and is linked to a pick-list which can get data from either one of: (a "**taxonomy**"; or a "**search**" of a data object as defined in a search configuration file). The structure of this element is demonstrated in the following example:

**The XML tag structure of the element `elSelect`** - **Example code 5b:**
```XML
<elSelect id="levelOfInfluenceDetails">
    <displays>
        <display show="true" mode="edit" widget="combobox">
            ...
        </display>
        <display show="true" mode="readonly" widget="label">
            ...
        </display>
    </displays>
    <data>
        ...
    </data>
    <fieldData dataType="string"/>
    <validations>
        ...
    </validations>
    <help show="true">
        ...
    </help>
</elSelect>
```

***

### 9. Element upload
The relative PATH in the XML to the element for **uploading files** in the Kwantu platform data object configuration file is:  `.elements.elUpload`. This element consists of the XML tags which are referenced above:
* `displays` refer to 2.2) above; and
* `fieldData` refer to 2.4) above.

**Elements `elUpload`** - **Example code 6c:**
```XML 
<elUpload id="uploadDocs">
    <displays>
        <display show="true" mode="edit" widget="camera">
            <label show="false">
                <i18n xml:lang="en">Capture photo</i18n>
            </label>
            <style width="90%"/>
        </display>
        <display show="true" mode="readonly" widget="preview">
            <label show="false">
                <i18n xml:lang="en">Preview photo</i18n>
            </label>
            <style width="90%"/>
        </display>
    </displays>
    <fieldData/>
</elUpload>
```
***
### 8. Element repeat
The remainder of this page is dedicated to 4. **`elRepeat`**, the XML element tag from immediately above.

| **Repeat definition: `elRepeat`** |
|:--------------------------------- |
|![](https://github.com/kwantu/platformconfiguration/blob/master/elRepeat.png)

The repeat configuration has two core elements:
1. **The repeat definition section** referenced below called `repeatDef`; and
1. **The repeat column section** referenced below called `repeatColumn`.

Both of these are expanded as follows:

| **Repeat definition: `repeatDef`** |
|:---------------------------------- |
|![](https://github.com/kwantu/platformconfiguration/blob/master/repeatDef.png)|

1.) **The repeat definition section** manages the overall behaviour of the grid, what is allowed etc. the following table shows the list of available XML element tags, their attributes and possible attribute-values and sub-elements, as well as a description of the function that is controlled by it.

| Tag        | Attributes / Sub-elements           | Function  | Notes  |
| :------------- |:-------------| :-----|:-----|
| `Addrows` | `userAdd` | This specifies that there will be a user button, and that the user may add a row to the grid clicking the button |Additional values are the minimum and maximum number of rows, If a row may be deleted, and labels for the buttons |
|  | `autoload`      | The rows are added automatically based on the values provided. These are one of the following: | (i) blank lines, (ii) a taxonomy, (iii) periods (such as quarters between a start and end date), (iv) a reference to another SDO, adding the same lines in another repeat or (v) Provision for a search adding a row for each returned value |
| `HeaderRow` |  | A header row is displayed | |
| `DataRows` |  | Data rows are displayed | |
| `SummaryRow` |  | A summary row is displayed | |
| `Columns` |  | Columns are displayed | |
| `Heading` |  | A heading is displayed | |
| `KeyValue` |  | Pointer to the field in the grid that contains the key values |This is by default a sequence number that is added automatically |

<br> 
The ability to specify a repeating column as part of tabular app user interface functionality is very valuable. This capability is discussed below as follows:<br>

| **Repeat details: `repeatColumn`** |
|:---------------------------------- |
|![](https://github.com/kwantu/platformconfiguration/blob/master/repeatColumn.png)

2.) **The repeat column section** defines each column in the grid individually, ordered by the sequence attribute. Optionally, the width of the column can be specified as a percentage. Within the "column", there are three basic tags, each of which acts as a container for yet other elements.

| Tag        | Attributes / Sub-elements           | Function  | Notes  |
| :------------- |:-------------| :-----|:-----|
| `repeatHeader` | `LabelsFromData` | Yes/No |If Yes, then the header row is populated with the label from the elements in the data row definition. |
|  | `Span`      | Default 1 | Ability to group columns together for specific columns |
| | `Label` | Specify a single label for the column directly as a label with natural language text | |
| | `ElField` | Specify a field to capture data in the header row | |
| `repeatData` | Span | Default 1 | Ability to group columns together for specific columns|
| | One of: (`ElField`,`elSelect`,`elupload`,`elRepeat`) | The elements to show in the data grid cell | |
| `repeatSummary` | `ElField` | Specify a field to capture  / show data in the summary row | This will usually be calculated data|
 

[More on Data object elements...](https://github.com/kwantu/platformconfiguration/wiki/Data-object-elements) <br>

***
The following is a  complete example of a data object file:
```XML
<entry xmlns="http://www.w3.org/2005/Atom" xmlns:kwantu="http://www.kwantumedia.com/2012/AtomExtension" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.w3.org/2005/Atom http://kwantu9data.kwantu.net:8080/exist/rest/db/kwantu-resource/schemas/indicatorConfigSchema/xml/kwantuSDOConfig.xsd">
    <id>urn:uuid:config_1_LevelofInfluence</id>
    <title type="text">LevelofInfluence details</title>
    <summary type="text">LevelofInfluence details</summary>
    <published>2014-07-04T15:39:08.315+05:30</published>
    <updated>2014-07-04T15:39:08.315+05:30</updated>
    <author type="user">
        <kwantu:community>10004</kwantu:community>
        <kwantu:profile>10007</kwantu:profile>
        <name>Admin</name>
    </author>
    <contributor>
        <kwantu:community>10004</kwantu:community>
        <kwantu:profile>10007</kwantu:profile>
        <name>Admin</name>
    </contributor>
    <icon src=""/>
    <link href="/db/data/10004/workspace/10004-10002/editor/.feed.entry/config_1_LevelofInfluence.entry.atom" rel="edit" type="application/atom+xml"/>
    <category term="config" label="Config" scheme="schemas/comment.xsd"/>
    <kwantu:control>
        <kwantu:global-meta-info>
            <kwantu:info key="indicator" value="config"/>
            <kwantu:info key="set" value="config"/>
            <kwantu:info key="app_id" value="10004-10002"/>
        </kwantu:global-meta-info>
        <kwantu:draft>true</kwantu:draft>
        <kwantu:moderation required="false" status=""/>
        <kwantu:privacy>
            <kwantu:add level="0">Everyone</kwantu:add>
            <kwantu:create level="0">Everyone</kwantu:create>
            <kwantu:read level="0">Everyone</kwantu:read>
            <kwantu:update level="0">Everyone</kwantu:update>
            <kwantu:delete level="0">Everyone</kwantu:delete>
        </kwantu:privacy>
        <kwantu:deleted profileId="" date="">false</kwantu:deleted>
        <kwantu:expired date="">false</kwantu:expired>
        <kwantu:status code="0">Active</kwantu:status>
        <kwantu:featured startDateTime="" endDateTime="">false</kwantu:featured>
        <kwantu:release date=""/>
        <kwantu:locked>
            <kwantu:reserved locked="false" date="" profileId="" expire="" requestRelease=""/>
            <kwantu:session locked="false" date="" profileId="" token="" expire="" requestRelease=""/>
            <kwantu:form locked="false" date="" profileId="" formId="" requestRelease=""/>
            <kwantu:device locked="false" date="" profileId="" deviceId="" requestRelease=""/>
        </kwantu:locked>
        <kwantu:refresh period="0">N/A</kwantu:refresh>
    </kwantu:control>
    <content>
        <kwantu:sequence num="1" current="true" locked="false">
            <kwantu:trace>
                <kwantu:timestamps>
                    <kwantu:submission>2014-07-04T15:39:08.315+05:30</kwantu:submission>
                </kwantu:timestamps>
                <kwantu:contributor>
                    <kwantu:community>10004</kwantu:community>
                    <kwantu:profile>10007</kwantu:profile>
                </kwantu:contributor>
                <kwantu:moderation required="false" status=""/>
            </kwantu:trace>
            <kwantu:data>
                <component xmlns="">
                    <identification id="LevelofInfluence" applicationId="10002" baseComponentType="indicator">
                        <name>
                            <i18n xml:lang="">Kwantu Default Content</i18n>
                        </name>
                        <documentation>
                            <i18n xml:lang="">Kwantu Default Content Indicator</i18n>
                        </documentation>
                    </identification>
                    <configuration>
                        <indicator id="LevelofInfluence">
                            <set id="LevelofInfluence" currentVersion="1.5.0" devVersion="1.5.0">
                                <version version="1.5.0">
                                    <versionInfo>
                                        <publish/>
                                        <upgradeInformation/>
                                        <documentation>
                                            <i18n xml:lang="en"></i18n>
                                        </documentation>
                                    </versionInfo>
                                    <settings>
                                        <heading>
                                            <i18n xml:lang="en"></i18n>
                                        </heading>
                                        <searchable>true</searchable>
                                        <dataStore>profile</dataStore> 
                                        <privacy>
                                            <add>
                                                <roles>
                                                    <role id="member">Member</role>
                                                </roles>
                                            </add>
                                            <create>
                                                <roles>
                                                    <role id="member">Member</role>
                                                </roles>
                                            </create>
                                            <read>
                                                <roles>
                                                    <role id="sysAdmin">System Administrator</role>
                                                    <role id="sysConfig">System Configurator</role>
                                                    <role id="admin">Administrator</role>
                                                    <role id="owner">Owner</role>
                                                    <role id="member">Member</role>
                                                </roles>
                                            </read>
                                            <update>
                                                <roles>
                                                    <role id="sysAdmin">System Administrator</role>
                                                    <role id="sysConfig">System Configurator</role>
                                                    <role id="admin">Administrator</role>
                                                    <role id="owner">Owner</role>
                                                </roles>
                                            </update>
                                            <delete>
                                                <roles>
                                                    <role id="sysAdmin">System Administrator</role>
                                                    <role id="sysConfig">System Configurator</role>
                                                    <role id="admin">Administrator</role>
                                                    <role id="owner">Owner</role>
                                                </roles>
                                            </delete>
                                        </privacy>
                                        <uiTemplates>
                                            <uiTemplate id="document_edit" name="Create/Edit View" mode="edit" uiLayoutId="edit">
                                                <uiDevice deviceType="Web"/>
                                                <uiDevice deviceType="Android"/>
                                            </uiTemplate>
                                            <uiTemplate id="document_read" name="View" mode="readonly" uiLayoutId="read">
                                                <uiDevice deviceType="Web"/>
                                                <uiDevice deviceType="Android"/>
                                            </uiTemplate>
                                        </uiTemplates>
                                    </settings>
                                    <uiLayouts>
                                        <uiLayout id="edit">
                                            <panelSet id="accCepFifteen">
                                                <panelType>
                                                    <accordion>
                                                        <requireOpenedPane>false</requireOpenedPane>
                                                        <selectedIndex>0</selectedIndex>
                                                    </accordion>
                                                </panelType>
                                                <panel id="panel1">
                                                    <display show="true">
                                                        <label>
                                                            <i18n xml:lang="en">Level of influence details</i18n>
                                                        </label>
                                                    </display>
                                                    <layout id="vbPanel2" orientation="vertical">
                                                        <element ref="hasInfluencedSolutions"/>
                                                        <element ref="uploadDocs"/>
                                                    </layout>
                                                </panel>
                                               
                                            </panelSet>
                                            <layout id="buttonBar" orientation="horizontal" align="left">
                                                <button id="saveButton" type="app.save" assignName="$root" style="prominent">
                                                    <label>
                                                        <i18n xml:lang="en">Save and close</i18n>
                                                    </label>
                                                </button>
                                                <button id="validateButton" type="app.validateForm" assignName="$root" style="normal">
                                                    <label>
                                                        <i18n xml:lang="en">✓ Check form validations</i18n>
                                                    </label>
                                                </button>
                                                <button id="saveAsDraft" type="app.saveAsDraft" assignName="$root" style="normal">
                                                    <label>
                                                        <i18n xml:lang="en">Save as draft</i18n>
                                                    </label>
                                                </button>
                                            </layout>
                                        </uiLayout>
                                        <uiLayout id="read">
                                            <panelSet id="accCepFifteen">
                                                <panelType>
                                                    <accordion>
                                                        <requireOpenedPane>false</requireOpenedPane>
                                                        <selectedIndex>0</selectedIndex>
                                                    </accordion>
                                                </panelType>
                                                <panel id="panel1">
                                                    <display show="true">
                                                        <label>
                                                            <i18n xml:lang="en">Action details</i18n>
                                                        </label>
                                                    </display>
                                                    <layout id="vbPanel2" orientation="vertical">
                                                        <element ref="hasInfluencedSolutions"/>
                                                        <element ref="uploadDocs"/>
                                                        
                                                    </layout>
                                                </panel>
                                               
                                            </panelSet>
                                        </uiLayout>
                                    </uiLayouts>
                                    <rules>
                                        <rule id="saveModel" event="onClick">
                                            <action>saveModel</action>
                                        </rule>
                                        <rule id="closeForm" event="onClick">
                                            <action>closeForm</action>
                                        </rule>
                                        <rule id="updateTitle" event="onSave">
                                            <action>updateTitle</action>
                                            <updates>
                                                <update source="/hasInfluencedSolutions" target="atom:title"/>
                                            </updates>
                                        </rule>
                                    </rules>
                                    <elements>
                                         <elSelect id="levelOfInfluenceDetails">
                                            <displays>
                                                <display show="true" mode="edit" widget="combobox">
                                                    <label show="true">
                                                        <i18n xml:lang="en">To what extent do you feel you have  influence over solutions to issues identified in your community?</i18n>
                                                    </label>
                                                    <style width="60%"/>
                                                </display>
                                                <display show="true" mode="readonly" widget="label">
                                                    <label show="true">
                                                        <i18n xml:lang="en">To what extent do you feel you have  influence over solutions to issues identified in your community?</i18n>
                                                    </label>
                                                    <style width="60%"/>
                                                </display>
                                            </displays>
                                            <data>
                                                <taxonomy id="ExtentOfInfluence" ref="ExtentOfInfluence" name="ExtentOfInfluence" baseExpr="TaxonomyItems/Item" sortExpr="Name/Int[@xml:lang = 'en']">
                                                    <codePath name="code">@Code</codePath>
                                                    <labelPath name="label">Name/Int[@xml:lang = 'en']</labelPath>
                                                </taxonomy>
                                                <subElements>
                                                    <assignSubElement id="code" dataType="string" sourcePath="code"/>
                                                    <assignSubElement id="label" dataType="string" sourcePath="label"/>
                                                </subElements>
                                            </data>
                                            <fieldData dataType="string"/>
                                            <validations>
                                                <validation seq="1">
                                                    <simple type="required" dataType="boolean" value="true"/>
                                                    <errorMessage>
                                                        <i18n xml:lang="en">This field is required</i18n>
                                                    </errorMessage>
                                                </validation>
                                            </validations>
                                             <help show="true">
                                                 <i18n xml:lang="en">Please select an option</i18n>
                                             </help>
                                        </elSelect> 
                                       <elUpload id="uploadDocs">
                                            <displays>
                                                <display show="true" mode="edit" widget="camera">
                                                    <label show="false">
                                                        <i18n xml:lang="en">Capture photo</i18n>
                                                    </label>
                                                    <style width="90%"/>
                                                </display>
                                                <display show="true" mode="readonly" widget="preview">
                                                    <label show="false">
                                                        <i18n xml:lang="en">Preview photo</i18n>
                                                    </label>
                                                    <style width="90%"/>
                                                </display>
                                            </displays>
                                            <fieldData/>
                                        </elUpload>
                                    </elements>
                                </version>
                            </set>
                        </indicator>
                    </configuration>
                </component>
            </kwantu:data>
        </kwantu:sequence>
    </content>
    <kwantu:map/>
    <kwantu:calendar/>
    <kwantu:tags/>
    <kwantu:likes/>
</entry>
```
