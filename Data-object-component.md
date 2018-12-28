The `component` XML element contains two(2) other XML elements as follows:

* `identification`
    * **Contains:** ![Screenshot document object identification element](https://github.com/kwantu/platformconfiguration/blob/master/Screenshot%20document%20object%20identification%20element.PNG):
    * `id` - Which is a natural language description
    * `applicationId` - Which is an unique numeric identifier. The example code indicates: **10002**
    * `baseComponentType` - Which is ... <rob> and can have the following values: ... <rob> . The example code indicates: **indicator**
    * `name`  - Which is a natural language name. The example code indicates: **Kwantu Default Content** and is in the `<i18n>` xml element tab, which is the Kwantu platform standard for natural language text.
    * `documentation` - Which is a natural language name. The example code indicates: **Kwantu Default Content Indicator** and is in the `<i18n>` xml element tab, which is the Kwantu platform standard for natural language text.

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

```

* `configuration`
    * **Contains:** ![Screenshot document object configuration element](https://github.com/kwantu/platformconfiguration/blob/master/Screenshot%20document%20object%20configuration%20element.PNG)                
    * `indicator`
    * `id` - - - - - - - Which is a variable identifying the DO. The example code indicates a value of: **LevelofInfluence** 
    * `set` - - - - - -- Which is an XML element for the **set id** of the DO. The example code indicates: null 
    * `id` - - - - - - - Which is a variable identifying the DO. The example code indicates a value of: **LevelofInfluence**
    * `currentVersion` - Which is a variable. The example code indicates a value of: **1.5.0**
    * `devVersion` - - - Which is a variable. The example code indicates a value of: **1.5.0**
    * `version` - - - -- Which is an XML element for the version of the DO. The example code indicates:
    * `version` - - - -- Which is an XML attribute for the version of the DO. The example code indicates:
    * `versionInfo` - -- Which is an XML element for the version information of the DO. The example code indicates two attributes: `publish` and 'upgradeInformation'
    * `publish` - - - -- Which is ... <rob>. The example code indicates: null
    * `upgradeInformation` - Which is . The example code indicates:
    * `documentation` - Which is a natural language narrative which the developer wishes to record. The example code indicates: **null** and is in the `<i18n>` xml element tab, which is the Kwantu platform standard for natural language text. The `xml:lang="en"` variable is set to **en** which is for English.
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
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
    * `` - Which is . The example code indicates:
Example code 2: