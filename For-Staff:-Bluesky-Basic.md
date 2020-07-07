
Start Bluesky:
Open any terminal and type 
```
bluesky8IDI
```
![Image1](https://user-images.githubusercontent.com/48140482/70270782-b8a4c600-176a-11ea-9083-da86a2f5f201.png)
![Image2](https://user-images.githubusercontent.com/48140482/70270781-b8a4c600-176a-11ea-8cbd-719917cf7c64.png)

Names for all motor/counter:
```
wa motor   
wa counter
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
Move relative is ```movr```



