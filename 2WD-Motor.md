## This is motor-run library part  on the D.I.Y 2WD type include on the RAS RC CAR.

### **Python Import**

If you are develop new type controller add file, is include into contents on the `import`.
````
...
from RAS_RC_Motor_2WD import *
...
````

### Function Call 

* 2WD_Foward()
* 2WD_Backward()
* 2WD_TurnLeft()
* 2WD_TurnRight()

### Sample code of joy_xiaomi.py

```
....
....
from RAS_RC_Motor_2WD import *
....
....
....
....
if action[6] == '02' and action[7] == '08': # D-pad left/right
   if action[4] == 'FF' and action[5] == '7F':
       print 'You pressed right on the D-pad'
       2WD_TurnRight()
   elif action[4] == '01' and action[5] == '80':
       print 'You pressed left on the D-pad'
       2WD_Toy_TurnLeft()
```