This page describes the element type `elSelect`.  It relates to **6.2) Data references** in the `elSelect` context of the [Data object component](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component) wiki page.

*** 

The following is a screenshot of the `elSelect` XML schema definition as viewed from the Oxygen XML editor.

| The elSelect tag: |
| :--------------- |
|![](https://github.com/kwantu/platformconfiguration/blob/master/elSelecttag.png)|

The `elSelect` provides for a component that selects a code and a label (as well as other elements) from a taxonomy. The data model created is a multi-valued property. In the `elSelect` example below, the data model which is created is:

```XML
<testCombo>
  <code></code>
  <label></label>
</testCombo>
```
The tag 'testCombo' is extracted from the `id` of the `elSelect`, whilst the sub-tag `code` is from the first `assignSubElement` `id`, and the `label` is from the second `assignSubElement` `id`. The values populated may be selected from a list displayed in a `dropdown`. This list is populated from a `taxonomy`.

The `displays` and `validations` tags are the same as discussed in `elField` above. However, in the `elSelect`, the data tag manages the access to the taxonomies. The widget in `elSelect` is `combobox`, which is a user interface and can bind with this multi-valued data model.

***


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
* The **`taxonomy`** tag is not the taxonomy definition. It is a pointer to the taxonomy, which first goes via the **__app config file `"taxonomies" [...]` array__**, which looks like the following code snippet from the [Application configuration file](https://github.com/kwantu/platformconfiguration/wiki/Application-configuration-file):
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
**What is vital to understand** 
1. is that to create the link, the `.elSelect.data.taxonomy.id' attribute must value must be the exact same value as that of the `taxonomies.global.id` attribute, which in this case is `"ExtentOfInfluence"`. What the platform does at run-time is to look-up the matching array array element `id` and retrieve the `"uuid": ` value. It is the `uuid` value that points to the required taxonomy in the taxonomies database. Refer to [Create an app](https://github.com/kwantu/platformconfiguration/wiki/Create-an-app). Don't be fooled by the fact that they are the same value in the example, because they can be different in other instances.
2. At run-time when the taxonomy is retrieved and presented to the user in the user interface as a pick list, two values will be returned and that is where the `subElements` tag comes into play, providing a mapping return mechanism for the data.
The taxonomy tag contains the following tabs and attributes of which only the `id` is not deprecated.
    * **`id`** attribute (more...)
    * **`codePath`** tab  (more...)
    * **`labelPath`** tab  (more...)
    * **'ref'** deprecated attribute  (more...)
    * **'name'** deprecated attribute  (more...)
    * **'baseExpr'** deprecated attribute  (more...)

* **`subElements`**
 This is the mechanism by which they are defined in one place and reused in multiple other configurations. The  `elField` element is the only element that contains "**Data references**" and this paragraph `elField`. No other element has a `data` references "element block". Data references are indirect pointer-links to data in stored in the database.


***

The most important thing in it is the data element which holds the following:

1. Taxonomy
2. subElements

## Taxonomy

The taxonomy is referred to in the following format.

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

## subElements

The subElements refer to additional data elements on the taxonomy that might need to be stored to the data model, other than only the code and the label. The assignSubElement.id will be added to the data model, and populated with data from the sourcePath – xPath statement to read a value from the taxonomy.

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
