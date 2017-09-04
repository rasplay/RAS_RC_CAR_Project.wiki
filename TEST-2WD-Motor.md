# This is motor-run library part  on the D.I.Y 2WD type include on the RAS RC CAR.

## how to use function call through controller software part create.


### **Python Import**

If you are develop new type controller add file, is include into contents on the `import`.
````
...
from motor import *
...
````

### Function Call 


* 2WD_Foward()
* 2WD_Backward()
* 2WD_TurnLeft()
* 2WD_TurnRight()

### Sample code of joy_xiaomi.py

```
if action[6] == '02' and action[7] == '08': # D-pad left/right
   if action[4] == 'FF' and action[5] == '7F':
       print 'You pressed right on the D-pad'
       2WD_TurnRight()
   elif action[4] == '01' and action[5] == '80':
       print 'You pressed left on the D-pad'
       2WD_Toy_TurnLeft()
```