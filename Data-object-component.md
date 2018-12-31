This page relates to the detailed description of the data object configuration file. **Note:** In this page, "XML element **tags**" and "XML element tag **attributes**" may be preceded with their (absolute or relative) PATH in order to provide orientation within the file structure. **For example: `configuration`.`indicator`.`set`.`id`**

***

# Component
The `component` XML element tag contains the core definition of the data object. It consists of the following two major sections which are elaborated on further below: <br>  
[**The first**](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#define-the-data-data-object-uniquely) defines the data object identifier. This should be unique across all data objects used in all applications. <br>
[**The second**](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#data-object-detail) provides the details and business rules for the identified data objects. The image below shows the outline of the configuration section: <br>


![Screenshot document object configuration tag](https://github.com/kwantu/platformconfiguration/blob/master/Screenshot%20document%20object%20configuration%20element.PNG) 
## Define the data data object uniquely
The identification id is specified in the following three places:
1. `identification`.`id`="LevelofInfluence" 
1. `configuration`.`indicator`.`id`="LevelofInfluence"
1. `configuration`.`indicator`.`set`.`id`="LevelofInfluence" <br>
The natural language name for the data object is defined in 
*  `identification`.`name`.`i18n`="Level of Influence" <br>
The rest of the attrbitutes will be deprecated. These include `applicationId`,`baseComponentType`, `documentation`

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

## Data object detail
The specification of the data object details take place in the following 5 sections:
1. [Version information section](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#1-version-information-section)
1. [Settings section](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#2-settings-section)
1. [uiLayouts section](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#3-uilayouts-section)
1. [Rules section](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#4-rules-section)
1. [Elements section](https://github.com/kwantu/platformconfiguration/wiki/Data-object-component#5-elements-section)

### 1. Version information section
This section will be deprecated. Use current example default values only for the following tags: `versionInfo`,`publish`,`upgradeInformation`,`documentation`

### 2. Settings section

This section relates to all the tags under the `component.configuration.indicator.set.version.settings`<br>
This section defines the following three aspects of a data object:
* Heading name
* Privacy settings that is not currently used and is a placeholder for future reference.
* The user interface templates that are relevant for this data object
* Unique key constraints.

These are shown in the example code below:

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
**Define the heading:**
`uiTemplate.heading`: This is a natural language heading for the DO. The example code is in the `<i18n>` xml element tag, which is the Kwantu platform standard for natural language text. The `xml:lang="en"` attribute is set to **en** which is for English.<br>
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

You also define any unique key constraints in the data where a data field has to comply with a unique constraint across all data instances of the data object in the community. The unique key constraints are defined as follows:
* `constraint.unique.element.id` which refers to an element id defined in the elements section
* `constraint.unique.scope` which currently may only be the value 'community' and defined the scope of the unique key

### 3. uiLayouts section
* This section is related to the previous `uiTemplates` section through the value of **`uiLayouts`.`uiLayout`.`Id`** and the value of **`uiTemplates`.`uiTemplate`.`id`**. Refer to the code sample above and below for an example.
* `uiLayouts.uiLayout.id` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panelSet.id` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panelSet.panelType.accordion.requireOpenedPane` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panelSet.panelType.accordion.selectedIndex` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.id` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.display.show` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.display.label.i18n`:  - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.display.label.i18n.xml:lang`: - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.display.label.i18n.#text`: - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.layout.id` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.layout.orientation` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.layout.align` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.layout.button` - Which is a repeating XML element tag which defines any number of buttons. 
* `uiLayouts.uiLayout.panel.layout.button.id` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.layout.button.type` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.layout.button.assignName` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.layout.button.style` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.layout.button.label.i18n.xml:lang` - Which is . The example code indicates:
* `uiLayouts.uiLayout.panel.layout.button.label.i18n.#text` - This is a natural language label for the button. The example: "Save and close".


**Example code 3:**
```XML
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
```

### 4. Rules section
The absolute PATH to the `rules` section in the DO config file is as follows: <br> `entry.content.kwantu:sequence.kwantu:data.component.configuration.indicator.set.version.rules`. <br>
Rules contains a list of rules, each with an `id`, `event`, and `action`.
* `.rules.rule.id` - Which is the set of rules for this DO. The example code indicates: "updateTitle"rule
* `.rules.rule.event` - Which is an event that will be triggered from the UI at runtime. The example code indicates: "onSave"
* `.rules.rule.action` - Which is a linked to an action that will be performed by the system in this event. Possible values are: ... <rob> . The example code indicates: "updateTitle"
* `.rules.rule.updates` - Which is . The example code indicates: "onSave"
* `.rules.rule.updates.update` - Which is a repeating tag containing `source` and `target`. The example code indicates:
* `.rules.rule.updates.update.source` - Which is . The example code indicates: "/hasInfluencedSolutions"
* `.rules.rule.updates.update.target` - Which is . The example code indicates: "atom:title"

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
The Elements section mirrors the MVC (model view controller) concept of other development platforms. The Elements section contains any number of `element` XML tags, each of which is made up in turn of any number of user interface widgets identified from the following list of XML element tags: 
1. **`elField`** : Provides control over the basic view of a field which is mapped to the data object.
1. **`elSelect`** : Provides an extension of the basic field view, providing a link to a list from which the user can pick an entry. 
1. **`elUpload`** : Provides a variation of the basic field which allows files to be uploaded into the data object.
1. **`elRepeat`** : Provides a container for a grid of rows and columns of cells including (header and footer) rows of cells, plus the possibility to be (horizontally or vertically) orientated, and for each cell to be a field of one of the preceding three types. This is a complicated control and it has its own [page.] (https://github.com/kwantu/platformconfiguration/wiki/elRepeat) <br> 
The elRepeat is a far more complicated control than the preceding three controls, that manages the definition of a grid of fields as defined by the previous three controls, with rows, columns, a header and footer row.

![](https://github.com/kwantu/platformconfiguration/blob/master/elRepeat.png)

The repeat configuration has two core elements, the definition section `repeatDef` and the details section `repeatColumn`.

**Repeat definition: `repeatDef`**

![](https://github.com/kwantu/platformconfiguration/blob/master/repeatDef.png)

The definition section manages the overall behaviour of the grid, what is allowed etc. the following table shows the list of available XML element tags, their attributes and possible attribute-values and sub-elements, as well as a description of the function that is controlled by it.

| Tag        | Attributes / Sub-elements           | Function  | Notes  |
| :------------- |:-------------| :-----|:-----|
| `Addrows` | userAdd | This specifies that there will be a user button, and that the user may add a row to the grid clicking the button |Additional values are the minimum and maximum number of rows, If a row may be deleted, and labels for the buttons |
|  | autoload      | The rows are added automatically based on the values provided. These are one of the following: | (i) blank lines, (ii) a taxonomy, (iii) periods (such as quarters between a start and end date), (iv) a reference to another SDO, adding the same lines in another repeat or (v) Provision for a search adding a row for each returned value |
| `HeaderRow` |  | A header row is displayed | |
| `DataRows` |  | Data rows are displayed | |
| `SummaryRow` |  | A summary row is displayed | |
| `Columns` |  | Columns are displayed | |
| `Heading` |  | A heading is displayed | |
| `KeyValue` |  | Pointer to the field in the grid that contains the key values |This is by default a sequence number that is added automatically |

**Repeat details: `repeatColumn`**

![](https://github.com/kwantu/platformconfiguration/blob/master/repeatColumn.png)

The "repeat column" defines each column in the grid individually, ordered by the sequence attribute. Optionally, the width of the column can be specified as a percentage. Within the "column", there are three basic tags, each of which acts as a container for yet other elements.

| Tag        | Attributes / Sub-elements           | Function  | Notes  |
| :------------- |:-------------| :-----|:-----|
| `repeatHeader` | `LabelsFromData` | Yes/No |If Yes, then the header row is populated with the label from the elements in the data row definition. |
|  | Span      | Default 1 | Ability to group columns together for specific columns |
| | One of Label | Specify a label for the column directly as a label | |
| | `ElField` | Specify a field to capture data in the header row | |
| `repeatData` | Span | Default 1 | Ability to group columns together for specific columns|
| | One of: (`ElField`,`elSelect`,`elRepeat`) | The elements to show in the data grid cell | |
| `repeatSummary` | `ElField` | Specify a field to capture  / show data in the summary row | This will usually be calculated data|

# Taxonomies

In certain instances taxonomies must be specified and maintained globally to ensure consistency of data. However, in other instances this makes no sense, and provision should be made for taxonomies to be specified on an application level, or even at a community or a community-adopted application level.

To accommodate this, each DO refers to a taxonomy only. This may be inherited from: the "global taxonomy library", or may be specified when configuring the application; Or it may be deferred to a taxonomy specified by the community that adopts the application.

In order to achieve the above, a fairly fixed structure is defined for taxonomies, and they are stored as data objects in the config bucket referenced by their UUID. There are the following scenarios:

1. The definer configuring a DO may define a taxonomy and define that this taxonomy may only be used for that specific DO. In such a case the taxonomy will be managed as a "global taxonomy" by the [data registry](https://github.com/kwantu/platformconfiguration/wiki/Glossary-of-terms,-dictionary-and-terminology).  An example is "a specific age breakdown" that needs to be used commonly by all users of the DO in order to ensure consistency of that data.
2. The definer may specify a taxonomy that is required at the "application level". In this case the taxonomy is specified by the application configuration, and not directly in the data registry. All adopters of the application will adopt the taxonomy with the application and use it accordingly. An example of such a taxonomy would be one in which some application specific calculation of a result is dependent on the taxonomy for instance. eg. Rating of satisfaction for a particular activity that might not apply to other applications.
3. The community adopting applications may want to specify their own taxonomy that defines the regions in which they are working, which is specific to that community.

The community includes a "taxonomy mapping file" that maps the taxonomy id in the DO configuration to the actual taxonomy that needs to be used. In that mapping file the scope for change at the application or community level may be specified.

<
1. `hierarchy`
1. `elGroup`
 ... <rob> ). 
>
[More...](https://github.com/kwantu/platformconfiguration/wiki/Data-object-elements) <br>
The absolute PATH to the `elements` section in the DO config file is as follows: <br> `entry.content.kwantu:sequence.kwantu:data.component.configuration.indicator.set.version.elements`. <br>

Each of the `elements` is made up of any number the following list of possible building blocks: (``, ``, ``)
* `.elements.elSelect.id` - Which is . The example code value is: `uploadDocs`.
* `.elements.elSelect.displays` - Which is . The example code value is: ``.
* `.elements.elSelect.displays.display.show` - Which indicates whether this tag must be displayed or not, indicated by the possible valuues `true` or `false`. The example code value is: `true`.
* `.elements.elSelect.displays.display.mode` - Which is . The example code value is: `edit`.
* `.elements.elSelect.displays.display.widget` - Which is . The example code value is: `combobox`.
* `.elements.elSelect.displays.display.label.show` - Which is . The example code value is: `true`.
* `.elements.elSelect.displays.display.label.i18n.xml:lang` - Which is . The example code value is: `en`.
* `.elements.elSelect.displays.display.label.i18n.xml:lang.Xtext` - Which is . The example code value is: `To what extent do you feel you have  influence over solutions to issues identified in your community?`.
* `.elements.elSelect.displays.display.style.width` - Which is . The example code value is: `60%`.
* `.elements.elSelect.data.taxonomy.id` - Which points to the id of a taxonomy referenced in the app config file. The example code value is: `ExtentOfInfluence`.
* `.elements.elSelect.data.taxonomy.ref` - Which is . The example code value is: `ExtentOfInfluence`.
* `.elements.elSelect.data.taxonomy.name` - Which is . The example code value is: `ExtentOfInfluence`.
* `.elements.elSelect.data.taxonomy.baseExpr` - Which is . The example code value is: `TaxonomyItems/Item`.
* `.elements.elSelect.data.taxonomy.sortExpr` - Which is . The example code value is: Name/Int[@xml:lang = 'en']``.
* `.elements.elSelect.data.taxonomy.codePath.name` - Which is . The example code value is: `code`.
* `.elements.elSelect.data.taxonomy.codePath.name.#text` - Which is . The example code value is: `@Code`.
* `.elements.elSelect.data.taxonomy.labelPath.name` - Which is . The example code value is: `label`.
* `.elements.elSelect.data.taxonomy.labelPath.name.#text` - Which is . The example code value is: `Name/Int[@xml:lang 
* `.elements.elSelect.data.subElements.id` - Which is . The example code value is: `code`.
* `.elements.elSelect.data.subElements.dataType` - Which is . The example code value is: `string`.
* `.elements.elSelect.data.subElements.sourcePath` - Which is . The example code value is: `code`.
* `.elements.elSelect.data.assignSubElement.id` - Which is . The example code value is: `label`.
* `.elements.elSelect.data.assignSubElement.dataType` - Which is . The example code value is: `string`.
* `.elements.elSelect.data.assignSubElement.sourcePath` - Which is . The example code value is: `label`.
* `.elements.elSelect.fieldData.dataType` - Which is . The example code value is: `string`.
* `.elements.elSelect.validations.validation.seq` - Which is . The example code value is: `1`.
* `.elements.elSelect.validations.validation.simple.type` - Which is . The example code value is: `required`.
* `.elements.elSelect.validations.validation.simple.dataType` - Which is . The example code value is: `boolean`.
* `.elements.elSelect.validations.validation.errorMessage.i18n.xml:lang` - Which is . The example code value is: `en`.
* `.elements.elSelect.validations.validation.errorMessage.i18n.#text` - Which is . The example code value is: `This field is required`.
* `.elements.elSelect.help.show` - Which is . The example code value is: `true`.
* `.elements.elSelect.help.i18n.xml:lang` - Which is . The example code value is: `en`.
* `.elements.elSelect.help.i18n.xml:lang.#text` - Which is . The example code value is: `Please select an option`.
* `.elements.elUpload.id` - Which is . The example code value is: `uploadDocs`.
* `.elements.elUpload.id.displays.display.show` - Which is . The example code value is: `true`.
* `.elements.elUpload.id.displays.display.mode` - Which is . The example code value is: `true`.
* `.elements.elUpload.id.displays.display.widget` - Which is . The example code value is: `true`.
* `.elements.elUpload.id.displays.display.label.show` - Which is . The example code value is: `true`.
* `.elements.elUpload.id.displays.display.label.i18n.xml:lang` - Which is . The example code value is: `en`.
* `.elements.elUpload.id.displays.display.label.i18n.#text` - Which is . The example code value is: `Preview photo`.
* `.elements.elUpload.id.displays.display.style.width` - Which is . The example code value is: `90%`.
* `.elements.elUpload.id.fieldData` - Which is . The example code value is: ``.

**Example code 5:**
```XML
<elements>
	 <elSelect id="'Level of influence details'">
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
```