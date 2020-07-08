

Names for all motor/counter:
```
wa motor   
wa counter
```

Look for specific motors (e.g. optics, table, and sample)
```
wa optics   
```

List details on motor *samplestage.z* (works for scans and macros too)
```
samplestage.z?
```

List script for plan AD_Acquire.py (defined upon startup):
```
AD_Acquire??
```

Move samplestage.z (height of sample, referred to as samz from here on) to 0.1 (mm):
```
mov samplestage.z 0.1
```
Move relative is `movr`



