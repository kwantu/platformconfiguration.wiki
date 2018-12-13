Created by Rob Worthington on Aug 03, 2017. Copied from Kwantu [Wiki](http://w.kwantu.net/display/CON/How+to+configure+a+periodic+workflow) on 2018-12-13.

## Introduction
Workflow processes may have one of three types.  Adhoc, periodic or cover page.  Periodic workflows are processes that repeat according to a specific frequency.  This will typically be monthly, quarterly or annually.  Periodic workflows will create a new sequence of both the sub process instance and the data object instance for each period.  This is useful if you need to monitor a project each month.

The new sequence of the data object will show the same data from the previous sequence, but allow you to over-write it with new data for the current sequence.

## Configuring a periodic workflow
Following is an example periodic workflow.  To add this replace the 'adhoc' periodType with the code below.  This code has three parameters that you can edit:
* Duration - how many periods will the workflow continue for?  Enter a number between 1 and 999
* First date - how will the user define the start date?  Currently only a manually defined start date is allowed.  In future, defaults will be possible
* Frequency - how frequently will the workflow operate?  Acceptable values are month, quarter, year.  The frequency you set here will be combined with the duration to determine how long the workflow will continue for


**Example periodic workflow:**
```javascript
                    "periodType": {
                        "periodic": {
                            "duration": {
                                "periods": 999
                            },
                            "firstDate": {
                                "user": {
                                    "_label": {
                                        "i18n": {
                                            "_id": "XXX",
                                            "en": "First date",
                                            "pt": "Data da inicio"
                                        }
                                    },
                                    "_show": true,
                                    "_type": "userSelected",
                                    "default": "today",
                                    "message": {
                                        "i18n": {
                                            "_id": "XXX",
                                            "en": "This is start date of period",
                                            "pt": "This is start date of period"
                                        }
                                    }
                                }
                            },
                            "frequency": {
                                "static": "month"
                            }
                        }
                    },
```
**Note:** Once you've defined the periodic section, you must also set a couple of other parameters.  These are the following:
* `"isEditable": false,` - This value must be set to false.  This will prevent users from editing an existing sequence.
* `"initiate": {`
* `"user": {`
* `"create": {`
* `"i18n": {`
* `"_id": "uuid",`
* `"en": "Capture monthly progress"`

The label for the '_create_' action should be set to something meaningful for both initiating the first period and for starting the next period.  The same button will show each time.

`"maxInstances": 999,` - This value must be set to how many periods you defined in the periodic section.  This element determines how many times the button to start a new period will show.  If you set it to 1, then the button will appear only for the first period, after which it wont be visible.





