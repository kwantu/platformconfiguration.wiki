Each workflow process must be defined as either a newSequence or a newInstance.  This article explains the difference between these two options and provides examples as to which you should use in which situation.

newSequence example:

```
"instanceType": {
                        "newSequence": {
                            "maxSequences": -1
                        }
                    },
```

newInstance example:

```
"instanceType": {
                        "newInstance": {
                            "maxSequences": -1,
                            "mayDelete": true,
                            "maxInstances": 1
                        }
                    },
```

# Deciding which option to use

The option to choose depends on the purpose of the workflow.  The following examples may help decide which to use.

| Example        | Explanation           | Configuration  |
| ------------- |:-------------:| -----:|
| Workflow process to create a new profile | The workflow will create a new instance.  It has a maximum of one instance for the process (ie there can be only one profile).  Multiple sequences are allowed.  Deletion of sub profile instances is not allowed. | ```"instanceType": {
"newSequence": {
"maxSequences": 1
}
}
``` |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |


newSequence type workflows should never specify the maximum number of instances.  Only one is ever allowed.