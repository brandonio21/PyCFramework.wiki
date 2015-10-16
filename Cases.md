Writing Cases for PyCFramework
==============================

**Cases** are test cases that will be used to test the solutions written by solution writers. These cases will eventually be used to test the contestants' solutions.


### Case Format ###
Cases are defined in the following format, by default:
cases/problem1_sample.json
```
{
    "cases" : 
    {
        "0" : {
            "input" : 1,
            "output": -1
        },
        "1" : {
            "input": 3,
            "output":2
        }
    }
}
```

Cases can also be defined to accept multiple inputs. If the ordering of the inputs is clear, define them as a list. If not, define them as an indexed dictionary. Examples of both are as follows:
cases/problem1_sample.json
```
{
    "cases" : 
    {
        "0" : {
            "input" : [1,2,3],
            "output": -1
        },
        "1" : {
            "input": [3,4,5],
            "output":2
        }
    }
}
```

cases/problem1_sample.json
```
{
    "cases" : 
    {
        "0" : {
            "input" : {"0": 1,
                       "1": 2,
                       "2": 3},
            "output": -1
        },
        "1" : {
            "input" : {"0": 3,
                       "1": 4,
                       "2": 5},
            "output":2
        }
    }
}
```

