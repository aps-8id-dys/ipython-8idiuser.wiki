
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

Move samplestage.z (height of sample, referred to as samz from here on) to 0.1 (mm):
```
mov samplestage.z 0.1
```
Move relative is ```movr```

Move pind4 in/out the beam (pind4 is the PIN diode downstream of the sample. Used for sample alignment):
```
move_pind4z_in()
move_pind4z_out()
```

Pre-align/Post-align
```
pre_align()
post_align()
```

Count all scalers by default time:
```
ct
```

Set default count time for scalers and scans (including pind4):
```
scaler1.preset_time.put(0.2)
```

Calculate x-ray flux based on results from `ct` (e.g. pind4):
```
flux(pind4, 100000)
```

Scan samz from -0.2 to 0.4, 21 points, plotting only pind4
```
RE(bp.rel_scan([pind4,lakeshore],samplestage.z,-0.2, 0.4, 21))
```

Change Q map file (e.g. for Rigaku):
```
rigaku.qmap_file='qzhang_whatever.h5'
```

Move center of si4 to the peak position on pind4 scan:
```
mov si4.hcen bec.peaks.cen['pind4']
```

Change temperature (te):
```
mov lakeshore.loop1.target 16 
```

Wait for 200 s or till temperature settles:
```
RE(lakeshore.loop1.wait_until_settled(timeout=25))
```

Change tolerance on temperature settlement to +/- 0.2:
```
mov lakeshore.loop1.tolerance 0.2
```




