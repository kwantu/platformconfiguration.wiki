Created by Rob Worthington, last modified on Aug 27, 2018 Go to start of metadata
Workflow transitions can be conditional based on values in a data object.  This allows you to show or hide different transitions depending on the choice.

operator
==
This will execute the transition if the value selected is equal to the data in the DO. You could also use != to execute a transition if it is not equal to
elementPath
doAcceptIssueForAction.code
The path for the element from which the conditionality will be read
context
subProcess
The context
setId
SDOIssue
The SDO
datatype
string
The data type
data
1
The value in the element
Following is a code example.