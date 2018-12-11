Data objects may have multiple user interface layouts.  These enable apps to present different aspects of the data model at different times.  Each uiLayouts may:

* Exclude a field defined in the data model
* Show a field defined in the data model
* Show a field as editable that is defined in the data model

Following is an example of when this may be useful.  In a project tracking app, a project registration data object may prompt a user to enter the project name, description and so on.  Once the project is active you may wish to allow users to edit some details of the project, but prevent them from changing others.  In this case you can define separate uiLayouts that are referenced in different workflows.

# Defining uiLayouts

In the example below, the configuration file has a uiLayout with the id 'edit'.  The elements referenced in this uiLayout must also be included in the data model section of the configuration file.

```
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

# Referencing uiLayouts

uiLayouts are referenced at the step level in the workflow configuration file.