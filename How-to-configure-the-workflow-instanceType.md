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

## Workflow process to create a new profile

In this example the workflow will create a new profile in your app.  In this case it must be limited to once instance only.  However, we can allow multiple sequences, as the data associated with the profile may need to be updated.


The workflow will create a new instance.  It has a maximum of one instance for the process (ie there can be only one profile).  Multiple sequences are allowed.  Deletion of sub profile instances is not allowed.

```
"instanceType": {
"newSequence": {
"maxSequences": 1
}
}
``` 



newSequence type workflows should never specify the maximum number of instances.  Only one is ever allowed.