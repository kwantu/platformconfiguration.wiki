[back](https://github.com/kwantu/platformconfiguration/wiki/Performance-APP)
# Setting up dashboards for the Performance App.

## The nodeResult data object

1. In the node result approved entry we are populating all the sequences upfront for all the reporting periods.
2. So if plan is of two years duration, then node result approved will contain 24 sequences.
3. validDate field represents each periodic cycle, and reportingDate field will contain the current reporting period in progress for the node. i.e. reportingDate will be same in all the sequences.
4. For all the transformed values currently default function of SUM is implemented. Later we will provide a way to define other functions from UI. But for DALRRD Sum is the only requirement.
5. Build is up on staging, so please start integration testing.
6. I also created one service to populate the same for already captured nodes. Please ping me if you already have data captured and want to use that.  
7. If all sound good then please push this information to the document for later references.
8. The structure of the node result is below with small description after the // about the field… please check that once…

```json
{
            "planningCycle": { // Blank - NOT IN USE
              "code": "",
              "label": ""
            },
            "planningDocument": { // Blank - NOT IN USE
              "code": "",
              "label": ""
            },
            "expectedResultsSummary": "", // Blank - NOT IN USE
            "reportingDate": "2021-04-30”,  // Current reporting period date
            "nodeOutline": "1.1.1.1”, //Outline of the current node
            "levelColorBackground": “", //Level background colour as per plan config
            "levelColorForeground": "",//Level foreground colour as per plan config
            "nodeLevel": “", //Levelnumber as per plan config
            "levelName": "",//Level Name as per plan config
            "nodeWeightToSiblings": “", //Weight of the node defined in nodeActivity
            "nodeMilestoneLabel": “", //Label of Mile stone achieved 
            "performanceRules": “", //Weight calculation type (Simple Average/Weighted Average/Discrete Milestone)
            "nodeName": "Improved programme/project effectiveness through evaluations”, //Label of the node
            "responsibleOrg": “", //From plan form
            "description": “", //NOT IN USE
            "nodeUUID": "b4491cd5-b615-4190-a8c6-598b09402fff",//Node UUID
            "validDate": "2021-04-30",//Valid date for the sequence
            "aggrPerformanceNode”:””,//Aggregated Performance of the node calculated from the contribution of its children
            "aggrPerformanceColourNode": { //Color as per aggregated performance of the node
              "code": ":",
              "label": ""
            },
            "averagePerformanceNode": “", //Average of the variance of "target - achieved” for all the questions on the node 
            "averagePerformanceColourForeground": “", //Average performance Foreground colour
            "averagePerformanceColourBackground": “", //Average performance background colour
            "reportedPerformance": “", //IF node contains questions then nodePerformance otherwise aggrPerformanceNode
            "nodePerformance": “", //Performance of the node from its questions
            "nodeColourPerformance": { //Color of the nodePerformance
              "code": "",
              "label": ""
            },
            "aggrTrDue": 1, //Count of all the questions in the node and all its descendants having a defined target (i.e number of question in entire branch where Target is not blank and not 0)
            "progress": "",//Related to partner activity
            "notStarted": “", ,//Related to partner activity
            "complete": “", ,//Related to partner activity
            "aggTrDenomNode": 0, ,//Count of targets achieved on the node (Doesn’t include children data)
            "aggrTrNotDue": 0, //Count of all the questions where target is either blank or 0 (Including self and entire branch)
            "aggTrValueNode": 0, //Count of Targets achived on descendant nodes (Does not include self)
            "nodeMilestoneLevel": “", //Milestone level
            "nodeMilestoneName": "",//Milestone Name
            "childPerformanceRepeat": { //Children data (This could be blank if children or any of its descendant is not captured yet. It will fill gradually if any of the node is captured at the leaf level)
              "summary": "",
              "header": "",
              "childPerformanceRepeatdef": {
                "childPerformanceRepeatData": [
                  {
                    "nodeOutline": "1.1.1.1",//Child outline
                    "aggrChildPerformance": 0, //aggrPerformanceNode of Child
                    "childColourPerformance": { //ColorreportiedPerformance
                      "uniqueIndex": "e5baa5ab",
                      "code": "#FF0000:#FFFFFF",
                      "label": "Red",
                      "_id": ""
                    },
                    "weightChildToSiblings": 100, //Weight as defined in nodeActivity
                    "aggrColourChildPerformance": {//Color aggrPerformanceNode
                      "uniqueIndex": "e5baa5ab",
                      "code": "#FF0000:#FFFFFF",
                      "label": "Red",
                      "_id": ""
                    },
                    "nodeLabel": "Improved programme/project effectiveness through evaluations",//Child label
                    "childPerformance": 0,//Child reportedPerformance
                    "nodeUUID": "ad2eabf8-e4bb-485b-bddd-64c825ebf47a",//UUID
                    "key": "",
                    "aggrTrDue": 1,//aggrTrDue of Child
                    "aggrTrNotDue": 0,//aggrTrNotDue of child
                    "aggTrValueNode": 0,//aggrTrValueNode of child
                    "reportedPerformance": 0//reportedPerformance of child
                  }
                ]
              }
            },
            "parentInfoRepeat": {
              "parentRepeatdef": {
                "InfoRepeatData": [ //Ancestor node information

			"parentLevelNumber": , //Level number of the parent
			 "parentUUID": , //UUID of the parent
			 "parentLabel"://Label of the parent

		]
              },
              "summary": "",
              "header": ""
            },
            "quesPerf": {
              "quesRef": {
                "quesData": [//Question information
                                       "locked": //Boolean true/false,
                                        "label": //Question label,
                                        "target": “", //Target value
                                        "actual": “", //Actual Value
                                        "audit": “", // Audit Value
                                        "percent": “", //Percent achived
                                        "weight": “", //Weight of the question as defined in the field form to calculate the performance
                                        "notDue": “", //Boolean true/false
                                        "trColour": “", //NOT IN USE
                                        "trValue": “" //1 if percent is 100% or above otherwise 0
]
              },
              "summary": "",
              "header": ""
            }
          }

```
## Outstanding items
There are few things pending in my list, but those are not needed for DALRRD, so I will cover them gradually.
```
//TODO - Pending work
//calculate trColor
//transformed values as per definition (Currently it is 1 is 100% 0 otherwise, but we need to pick from UI)
//higher better lower better (Formula to be applied)
//question level colors //Question level overriding of the color scheme
//parent node level colors // Node level overriding of the color scheme
//TR aggregation function is sum by default - do we need a way to define ?
```