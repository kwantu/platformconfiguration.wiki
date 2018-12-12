![](https://github.com/kwantu/platformconfiguration/blob/master/elSelecttag.png)

The elSelect provides for a component that selects a code and a label (as well as other elements) from a taxonomy. The data model created is a multi-valued property for example. In the below example of elSelect the data model which is created is:

```XML
<testCombo>
  <code></code>
  <label></label>
</testCombo>
```
The tag 'testCombo' is extracted from id of the elSelect, whilst the sub-tag 'code' is from first assignSubElement id, and the label is from second assignSubElement id. The values populated is selected from a list displayed in a dropdown. The list is populated from a taxonomy.

The displays and validations tags are the same as discussed in elField above. However, in the elSelect, the data tag manages the access to the taxonomies. The widget in elSelect is combobox, which is a user interface and can bind with this multivalued data model.

The most important in it is data element which holds:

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
