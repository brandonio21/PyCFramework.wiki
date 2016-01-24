Example Workflow
================
Below is a very small commented example workflow for using PyCFramework.


```
$ # See what problems I have to do
$ ./runner.py todo Brandon
Todo for Brandon:
1 in Java
1 in Python

$ # Work on a problem
$ vim Brandon/Problem1.java
$ ./runner.py todo Brandon
Todo for Brandon:
1 in Python

$ # Test the problem
$ ./runner.py test Brandon --problems 1 --language Java
$
$ # No output indicates pass. Ensure everyone else passes problem 1 as well..
$ ./runner.py test --problems 1
$
$ # No output indicates that everyone passes problem 1! 

```