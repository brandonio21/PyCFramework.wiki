Generating Templates
====================
Templates in PyCFramework are defined as code-stubs which parse input, delegate to a user-implemented method, parse the output, and print it to stdout. Templates are tedious to write by hand, especially for a competition with lots of problems.

To generate templates using PyCFramework, invoke `./runner.py template --problem <problem> --language <language>`. To generate templates for all problems and languages, invoke `./runner.py template`

Type Deduction
--------------
To generate a template, PyCFramework must first be aware of the input/output types for the problem. It does this using [pyjsontypes](https://github.com/ucsd-wic-bpc/pyjsontypes), where the input/output types are deduced from the case files. Thus, some cases must be completed for a problem before its template is generated.

Data File
---------
PyCFramework has no way of determining the unique method and argument names for each problem. Nor can it autogenerate the header-comment for each method. Therefore, a data file for each problem must be created before its template can be generated. By default, data files are located in the path `data/problemX.json` and are of the following format:

data/problem3.json
```json
{
    "method": "methodName",
    "args": ["argumentOneName", "argumentTwoName"],
    "header": "User-Method Header comment"
}
```

Of course, multi-line header comments may also be provided using a JSON List

data/problem3.json
```json
{
    "method": "methodName",
    "args": ["argumentOneName", "argumentTwoName"],
    "header": ["argumentOneName: int - The first argument",
               "argumentTwoName: double - The second argument",
               "return: int the floor of the sum of the two args"]
}
```

Output
------
By default, generated templates are put in `Solutions/Templates/Generated`. However, the output folder can be specified via the `--output` flag, eg `./runner.py --problem 1 --language Python --output py_templates`