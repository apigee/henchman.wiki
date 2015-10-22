## What is a Module?


## Creating a Module
Inputs to modules will be in the format of a JSON string.  Modules should read system input and apply it through a JSON parser.  In the case of a module written in python, using json.loads(...) is recommended.  In addition, 
all modules should return a json object with the fields:   
*Msg: 
*Output
*State  
('ok' , 'changed', 'skipped', 'failed', 'unreachable')

This is a skeleton of a module written in python.  Refer to the shell module for a more detailed example.
```python
#!/usr/bin/env python

import sys
import json
import os
import subprocess

# convert the input string to a json format
params = json.loads(sys.stdin.read())

# Params for this module
# foo:  does bar
# bar:  does foo
result = {}
try:
    foo = params.get("foo", "/bin/sh")
    bar = params.get("bar")

    if not foo:
        raise Exception("Required parameter 'foo' not found")
    
    result["status"] = "ok"
    result["output"] = "Generally the output of the functions"
    result["msg"] = "Successfully exec'ed command"
except Exception as e:
    result["status"] = "error"
    result["msg"] = str(e)

# convert the result to a json string to be consumed by henchman
print json.dumps(result)
```
## List of Modules Available
#### copy
Copy the specified file to the destination.
Params:
* src - location of file to be copied
* dest - location of file to be stored

#### template
Renders and copies over a file.
Params:
* src - location of file to be copied
* dest - location of file to be stored

#### shell
Runs a shell command.
Params:
* chdir - cd into the given directory to execute the shell command
* shell - The shell to use, by default it's /bin/sh
* cmd - The command to run. Wrapped by quotes if there are spaces. (required)
* loglevel - if debug, it shows you the entire output as part of 'output' key

#### rpm
Install a package using rpm.
Params:
* url - url that provides the rpm that should be installed
* loglevel - if debug, it shows you the entire output as part of 'output' key

#### yum
Install a package using yum.
Params:
* package - the name of the package to be installed
* loglevel - if debug, it shows you the entire output as part of 'output' key