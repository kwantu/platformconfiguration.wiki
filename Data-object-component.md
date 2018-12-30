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

```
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
    * **`uiLayouts` Structure:** ![Screenshot document object uiLayouts element](https://github.com/kwantu/platformconfiguration/blob/master/Screenshot%20document%20object%20uiLayouts%20element.PNG)
    * `uiLayouts` - Which is . The example code indicates:
    * `uiLayout` - Which is . The example code indicates:
    * `id` - Which is . The example code indicates:
    * `panelType` - Which is . The example code indicates:
    * `accordion` - Which is . The example code indicates:
    * `requireOpenedPane` - Which is . The example code indicates:
    * `selectedIndex` - Which is . The example code indicates:
    * `panel` - Which is . The example code indicates:
    * `id` - Which is . The example code indicates:
    * `display` - Which is . The example code indicates:
    * `show` - Which is . The example code indicates:
    * `label` - Which is . The example code indicates:
    * `layout` - Which is . The example code indicates:
    * `id` - Which is . The example code indicates:
    * `orientation` - Which is . The example code indicates:
    * `element` - Which is . The example code indicates:
    * `element` - Which is . The example code indicates:
    * `layout` - Which is . The example code indicates:
    * `id` - Which is . The example code indicates:
    * `orientation` - Which is . The example code indicates:
    * `align` - Which is . The example code indicates:
    * `button` - Which is . The example code indicates:
    * `id` - Which is . The example code indicates:
    * `type` - Which is . The example code indicates:
    * `assignName` - Which is . The example code indicates:
    * `style` - Which is . The example code indicates:
    * `label` - Which is . The example code indicates:

**Example code 3:**
```javascript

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
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:


### 5. Elements section
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
Example code 2: