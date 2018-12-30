The `component` XML element contains the core definition of the data object. it consists of two major sections. 
The first defines the data object identifier. This should be unique accross all data objects used in all applications
The second provides the details and business rules for the identified data objects. The image below shows the outline of the configuration section:

![Screenshot document object configuration element](https://github.com/kwantu/platformconfiguration/blob/master/Screenshot%20document%20object%20configuration%20element.PNG) 

## Define the data data object
The identification id is specified in three places
* `identification`.`id`="NTIPTheoryClassCourseIntakeAssessment" 
* `configuration`.`indicator`.`id`="NTIPTheoryClassCourseIntakeAssessment"
* `configuration`.`indicator`.`set`.`id`="NTIPTheoryClassCourseIntakeAssessment"
The natural language name for the data object is defined in 
*  `identification`.`name`.`i18n`="Kwantu Default Content"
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
--> extend this to include the set.id

---> willem: add code up to the version tag.
---> highlight the identification.id= indicator.id= set.id= that all must be the same as the indicator id. 
---> Specify the descriptive name identification.name.i18n
rest are all defaults to use as in the example
```

* `configuration`
    * **Contains:**                
    * `indicator` - Which is ... <rob>.  It must contain a value identical to the `indicator` tag `id` attribute value **and** the `identification` tag `id` attribute.
    * `id` - Which is a variable identifying the DO. The example code indicates a value of: **LevelofInfluence**.  It must contain a value identical to the `indicator` tag `id` attribute value **and** the `identification` tag `id` attribute.
    * `set` - Which is an XML element for the **set id** of the DO. 
    * `id` - Which is a variable identifying the DO. The example code indicates a value of: **LevelofInfluence**. It must contain a value identical to the `indicator` tag `id` attribute value **and** the `identification` tag `id` attribute.
    * `currentVersion` - Which is a variable. The example code indicates a value of: **1.5.0**
    * `devVersion` - Which is a variable. The example code indicates a value of: **1.5.0**
    * `version` - Which is an XML element for the version of the DO. The example code indicates:
    * `version` - Which is an XML attribute for the version of the DO. The example code indicates:

## Data object detail

### versionInfo section
This section will be deprecated. Use current example default values only for the following tags: `versionInfo`,`publish`,`upgradeInformation`,`documentation`


    * `settings` - Which is an XML element containing the settings of the DO. The example code indicates a value of **null**
    * `heading` - - Which is a natural language heading for the DO. The example code indicates: **null** and is in the `<i18n>` xml element tab, which is the Kwantu platform standard for natural language text. The `xml:lang="en"` variable is set to **en** which is for English.
    * `searchable` - Which is an XML element indicating if the DO is searchable and can be true or false. The example code indicates a value of **true**
    * `dataStore` - Which is an XML element indicating if the DO is a profile stored in the database. **That is the only possible value** because all data stored in the Kwantu platform is stored in profiles, which are instances of the DO. The example code indicates a value of **profile**
    * `privacy` - Which is an XML element of action verbs: (`add`, `create`, `read`, `update`, `delete`) within which a list of roles that may perform the actions is specified for instances of the DO. The example code indicates one XML element for each action. Each action in turn has a `roles` element and with in that, any number of `role` elements. In the example code the read action may be performed by five(5) roles, one of which is a `role` with an `id` variable `= sysAdmin` while the role contents is "System Administrator".
    * **uiTemplese** structure ![Screenshot document object uiTemplates element](https://github.com/kwantu/platformconfiguration/blob/master/Screenshot%20document%20object%20uiTemplates%20element.PNG)
    * `uiTemplates` - Which is an XML element containing any number of "user interface templates". The example code contains two(2) "user interface template" elements.
    * `uiTemplate` - Which is an XML element containing four(4) variables (id, name, mode, uiLayoutId) and 'uiDevice' elements. The example code indicates has `id` variables
    * `id` - Which is a variable with possible values: ("document_edit", "document_read", "document_delete"). if there is no `uiTemplate` with one of these values then it will not be a possibility in an app that uses the DO.
    * `name` - Which is a variable with possible values: ("Create/Edit View", "View", "Update", "Delete")
    * `mode` - Which is a variable with possible values: ("edit", "readonly", "update", "delete")
    * `uiLayoutId` - Which is a variable with possible values: ("edit", "read", "update", "delete")
    * `uiDevice` - Which is an XML element containing the `deviceType` variable which has the possible values of "Web" or "Android". The example code indicates two(2) `uiDevice` element entries, one for each possibility ("Web" and "Android").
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
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
Example code 2: