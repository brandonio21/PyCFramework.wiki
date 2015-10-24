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
The above example had two test cases (case #0 and #1), each with integer outputs.

And with an array is input:  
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
The above example had two test cases (#0 and #1), each with array (of 3 integers) inputs and an integer output

Cases can also be defined to accept multiple inputs. The inputs should be defined as an ordered dictionary. Examples are as follows:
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
The above example had two test cases (#0 and #1), each with 3 integer inputs and an integer output


cases/problem1_sample.json
```
{
    "cases" : 
    {
        "0" : {
            "input" : {"0": [1,2,3,4,5],
                       "1": [4,5,6,7,8]}
            "output": -1
        },
        "1" : {
            "input" : {"0": [5,4,3,2,1],
                       "1": [1,2,3,4,5]}
            "output":2
        }
    }
}
```

2D arrays can be provided in the same fashion:  
cases/problem1_sample.json
```
{
    "cases" : 
    {
        "0" : {
            "input" : {"0": [[1,2,3,4,5],
                             [6,7,8,9,10]],
                       "1": [[1,2,3],
                             [4,5,6],
                             [7,8,9]]}
            "output": -1
        },
        "1" : {
            "input" : {"0": [[1,2,3],
                             [4,5,6],
                             [7,8,9]],
                       "1": [[1,2,3,4,5,6,7],
                             [8,9,10,11,12,13,14]]}
            "output":2
        }
    }
}
```