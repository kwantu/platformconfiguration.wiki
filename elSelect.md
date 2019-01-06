# A. Introduction

The concept of a pick-list in the user interface is configured through the `elSelect` element block type. This page describes the `elSelect` (element type and how it works) in detail. The `elSelect` tab is only one of the 4 possible elements in the `elements` XML tab container. The **6.2) Data references** section of the [Data object component](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component) wiki page redirects to the [The data tag](https://github.com/kwantu/platformconfiguration/wiki/elSelect#b3-the-data-tag) sub-heading below.  The **`elSelect`** is an element block type within the `elements` user interface tab. There are only 4 possible element block types in total, ie: ( [`elfield`](https://github.com/kwantu/platformconfiguration/wiki/elField), [`elSelect`](), [`elUpload`](https://github.com/kwantu/platformconfiguration/wiki/elUpload), [`elRepeat`](https://github.com/kwantu/platformconfiguration/wiki/elRepeat) ).  There is a page dedicated to each.

*** 
# B. The structure of the elSelect element
<br>
The following is a screenshot of the `elSelect` XML schema definition as viewed from the Oxygen XML editor provides an overview of the elSelect element that is defined by and elSelect tag and the element blocks.

| The elSelect tag: |
| :---------------- |
|![](https://github.com/kwantu/platformconfiguration/blob/master/elSelecttag.png)|

## B1. id Attribute
The `id` attribute identifies it uniquely in the data object configuration file.<br>

Furthermore, the id attribute defines the field name with the same name in the data model. Therefore make sure that the id attribute value have no characters that are not allowed in a json tag.<br>
Ine the case of the elSelect the field in the data model for the elSelect element also has two child elements:
1. **code ** which holds the code from the lookup taxonomy or search
2. **label ** which holds the user visible label from the taxonomy or search. 

In the `elSelect` example below, the id value was "testCombo" data model which is created automatically is:

```javascript
{ "testCombo":
  {
  "code": ""
  "label": ""
   }
}
```

The `testCombo` tag is extracted from the `id` of the `elSelect`, whilst the `code` sub-tag comes from the first `assignSubElement` `id`; and the `label` comes from the second `assignSubElement` `id`. The values populated may be selected from a list displayed in a `dropdown`. This list is populated from a `taxonomy`.

The `displays` and `validations` tags are the same as discussed in `elField` above. However, in the `elSelect`, the `data` tag manages the access to the taxonomies. The `widget` in `elSelect` is `combobox`, which is a user interface feature and can bind with this multi-valued data model.

***

## B2. The `displays` tag

Because the `displays` tag is common to all four of the possible element block types, the `displays` tag is described in the **6.1) User interface displays** section under the **6. Element building blocks** heading of the [Data object component](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component) page.

## B3. The `data` tag

The most important thing inside the `elSelect` tag is the `data` tab, which contains the following two tabs: <br>
1. `taxonomy`
2. `subElements`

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
The **`data`** tag consists of the following tags:
* (**Note:** The **`taxonomy`** tag is not the definition of a taxonomy, but rather an indirect link to a taxonomy in the taxonomy database. It is an indirect pointer to the taxonomy. It is indirect because it goes:
   * **first** via the **__app config file's `"taxonomies" [...]` array__**, which looks like the following code snippet from the [Application configuration file](https://github.com/kwantu/platformconfiguration/wiki/Application-configuration-file) and
   * **second**, it uses the `uuid` found there as the key to retrieve the the actual taxonomy from the taxonomy database:
```XML
"taxonomies": [
	{
		"global": {
			"version": "1",
			"id": "ExtentOfInfluence",
			"uuid": "ExtentOfInfluence"
		}
	},
        {...},
        ...
        {...}
```

The `data` tab is important because it directs the user interface where to find the data it needs. 

**The following two vital things need to be understood about the `data` tag:**
1. The `.elSelect.data.taxonomy.id` attribute value must be exactly same value as that of the `taxonomies.global.id` attribute, which in this example is `"ExtentOfInfluence"`. What the platform does at run-time is to look-up the matching array element `id` and retrieve the `"uuid": ` value. It is the `uuid` value that points to the required taxonomy in the taxonomies database. Refer to [Create an app](https://github.com/kwantu/platformconfiguration/wiki/Create-an-app). Don't be fooled by the fact that the `id` and the `uuid` are the same value in the example, because they may be different in other instances, when a lower level taxonomy overrides the generic top level taxonomy. They are the simply the same here for convenience sake.
2. At run-time when the taxonomy is retrieved and presented to the user in the user interface as a pick list, two values will be returned from the pick-list by the act of selecting an item from within the pick-list and that is where the **`subElements`** tag comes into play, providing a mapping return mechanism for the data from the pick list to the data object.

### B3.1 The `taxonomy` tag

The `taxonomy` tag contains the following attributes of which only the `id` is not deprecated.
* The **`id`** attribute identifies which taxonomy entry in the app config file identifies the `uuid` of the  required taxonomy.
* The **'ref'**      deprecated attribute
* The **'name'**     deprecated attribute
* The **'baseExpr'** deprecated attribute

The following tabs are contained in the `taxonomy` tab:
* The **`codePath`** tab specifies the xQuery codePath that will retrieve the picked item code that will be returned from the UI pick-list.
* The **`labelPath`** tab  The label path is a natural language receptacle for the natural language label that the pick-list returns when the user selects an item from it.

### The `subElements` tab
The tab contains the following pair of `assignSubElement` tabs, each of them with an `id`, a `dataType` and `sourcePath` attribute: 
1. **`assignSubElement`**    
    * When **`id="code"`**, then the `assignSubElement` refers to the code of the item selected in the pick-list.
    * When **`dataType="string"`** then the data type of the code is a string of characters. See **Table of data type attribute values:** on the [Data object component](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component) page.
    * When **`sourcePath="code"`** Then... <rob> Other possible values for `sourcePath` are: ("", "", ... "") <rob>
2. **`assignSubElement.id`**   
    * When `id="label"` , then the `assignSubElement` refers to the natural language text of the item selected in the pick-list.
    * When `dataType="string"` same as above.
    * When `sourcePath="label"`  Then... <rob> Other possible values for `sourcePath` are: ("", "", ... "") <rob>
This is the mechanism by which they are defined in one place and reused in multiple other configurations. The  `elField` element is the only element that contains "**Data references**" and this paragraph `elField`. No other element has a `data` references "element block". Data references are indirect pointer-links to data in stored in the database.


***

The taxonomy is referred to in the following XML format.

```XML
<taxonomy id="UserLookupTaxonomy" ref="UserLookupTaxonomy" name="UserLookupTaxonomy" baseExpr="TaxonomyItems/Item" sortExpr="Name/Int[@xml:lang = 'en']">
    <codePath name="code">@Code</codePath>
    <labelPath name="label">Name/Int[@xml:lang = 'en']</labelPath>
</taxonomy>
```

| Term        | Description           |
| ------------- |:-------------|
| taxonomy id      | Has to be unique across the SDO |
| ref | Is the reference of the taxonomy file. This is the taxonomy file that points to the application and community profile lists of taxonomies  |
| baseExpr | is standard and is the filter on the taxonomy file |
| sortExpr | is standard |
| codePath | Xpath used to extract the code element from the taxonomy. Note that the value will be stored in the SDO data model with the tag name in the 'name' attribute. 'code' in this case. |
| labelPath | Xpath used to extract the label element from the taxonomy. Note that the value will be stored in the SDO datamodel with the tag name in the 'name' attribute. 'label' in this case. |

So, an array of all the items are created, and displayed in the selectable list view in combobox. On selection the code and label portions will be assigned to the data model code and label property.

### B3.2 The `subElements` tag

The `subElements` tag refers to additional data fields in the taxonomy that might be necessary to store in the data model, (other than only the code and the label). The `assignSubElement.id` will be added to the data model, and populated with data from the sourcePath – xPath statement to read a value from the taxonomy. <rob> [Provide reference to context...] 

```XML
  <subElements>
    <assignSubElement id="code" dataType="" sourcePath="code"/>
    <assignSubElement id="label" dataType="" sourcePath="label"/>
  </subElements>
```

```XML
<elSelect id="testCombo">
  <displays>
  <display show="true" mode="edit" widget="combobox">
    <label show="true">
    <i18n xml:lang="en">This is Combobox</i18n>
    <i18n xml:lang="pt">This is Combobox</i18n>
    </label>
  </display>
  <display show="true" mode="readonly" widget="label">
    <label show="true">
    <i18n xml:lang="en">This is Combobox</i18n>
    <i18n xml:lang="pt">This is Combobox</i18n>
    </label>
  </display>
  </displays>
  <fieldData dataType="string"/>
  <validations>
  <validation seq="1">
    <simple type="required" dataType="boolean" value="true"/>
    <errorMessage>
    <i18n xml:lang="en">Please select an option</i18n>
    <i18n xml:lang="pt">Please select an option</i18n>
    </errorMessage>
  </validation>
  </validations>
  <data>
  <taxonomy id="UserLookupTaxonomy" ref="UserLookupTaxonomy" name="UserLookupTaxonomy" baseExpr="TaxonomyItems/Item" sortExpr="Name/Int[@xml:lang = 'en']">
    <codePath name="code">@Code</codePath>
    <labelPath name="label">Name/Int[@xml:lang = 'en']</labelPath>
  </taxonomy>
  <subElements>
    <assignSubElement id="code" dataType="" sourcePath="code"/>
    <assignSubElement id="label" dataType="" sourcePath="label"/>
  </subElements>
  </data>
</elSelect>
```
