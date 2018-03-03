To setup the model we need to execute the below.

```
from OMPython import OMCSessionZMQ

omc = OMCSessionZMQ()

omc.sendExpression("loadFile(getInstallationDirectoryPath() + \"../Users/Lucas/Desktop/AROtracking/trackingARO/Satellite.mo\")")

```
To check if the model is loaded we run the following command
```
omc.sendExpression("isModel(Satellite)")
```
To instantiate the model we run the following 
```
omc.sendExpression("instantiateModel(Satellite)")
```
