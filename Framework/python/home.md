# Python Adapter

The python adapter behaves differently than the C# and Unity adapter. Dynamic loading of MMUs was disabled due to several reasons: 

* different MMUs have different and partially excluding requirements w.r.t. python version, environment and packages. 
* dynamic loading of MMUs is not sufficiently supported by python compilers in order to create executables for easier deployment

## Usage of Python Adapter: Direct inclusion

In order to directly include the adapter to the project, please consider of the following project structure, where python contains this git project. This method is ideal for further development and debugging of the python adapter. 

- MMU1
- MMU2
- python / MMIStandard
- python / MMIPython
- main.py

Now inside the main.py, MMUs can be loaded and the Adapter can be started: 

```python
import sys, os
sys.path.append("python")

import PythonAdapter as PythonAdapter
from MMU1 import MMUImpl as MMU1
from MMU2 import MMUImpl as MMU2

if __name__ == "__main__":
  descriptions = []
  # load descriptions
  for mmu in ["MMU1", "MMU2"]:
    with open(os.path.join(mmu, "description.json"), "r") as f:
      descriptions.append(" ".join(f.readlines()))
      
  # Start Python Adapter
  PythonAdapter.start_adapter([(descriptions[0], MMU1), (descriptions[1], MMU2)])
```

## Usage of Python Adapter: deployment of MMI Python as a python module

An alternative deployment of the adapter can be done by first deploying the MMIPython and MMIStandard modules as python modules using the deploy.cmd script within this repository. 

After deploying the modules to the python environment, any main function can be used to start the python adapter using the PythonAdapter class:

!!! -- this has to be checked!

```python
from MMIPython import PythonAdapter
# ... import or define MMUClass here
PythonAdapter.start_adapter([(description_string, MMUClass)])
```