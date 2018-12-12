Created by Rob Worthington on Sep 27, 2017. . Copied from Kwantu [Wiki](http://w.kwantu.net/display/CON/How+to+hide+the+appProfile+data+object) on 2018-12-12.

'''JASON
<elField id="website">
                                            <displays>
                                                <display show="true" mode="edit" widget="textbox">
                                                    <label show="true">
                                                        <i18n xml:lang="en">Website</i18n>
                                                        <i18n xml:lang="pt">Website</i18n>
                                                    </label>
                                                </display>
                                                <display show="true" mode="readonly" widget="link">
                                                    <label show="true">
                                                        <i18n xml:lang="en">Website</i18n>
                                                        <i18n xml:lang="pt">Website</i18n>
                                                    </label>
                                                </display>
                                            </displays>
                                            <fieldData dataType="string"/>
                                            <validations>
                                                <validation seq="1">
                                                    <simple type="pattern" dataType="string" value='"^(http:\/\/www\.|https:\/\/www\.|http:\/\/|https:\/\/)?[a-z0-9]+([\-\.]{1}[a-z0-9]+)*\.[a-z]{2,5}(:[0-9]{1,5})?(\/.*)?$"'/>
                                                    <errorMessage>
                                                        <i18n xml:lang="en">Please enter the URL</i18n>
                                                        <i18n xml:lang="pt">Please enter the URL</i18n>
                                                    </errorMessage>
                                                </validation>
                                            </validations>
                                        </elField>
```
