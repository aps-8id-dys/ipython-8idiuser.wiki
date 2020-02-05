
Start Bluesky:
Open any terminal and type 
```
bluesky8IDI
```
![Image1](https://user-images.githubusercontent.com/48140482/70270782-b8a4c600-176a-11ea-9083-da86a2f5f201.png)
![Image2](https://user-images.githubusercontent.com/48140482/70270781-b8a4c600-176a-11ea-8cbd-719917cf7c64.png)

Names for all motor:
```
wa motor
```

Names for all counter:
```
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

Move pind4 into the beam (pind4 is the PIN diode downstream of the sample. Used for sample alignment):
```
move_pind4z_in()
```

Move pind4 out of the beam (After the alignment and before commencing image acquisition):
```
move_pind4z_out()
```

(Notice: ```pre_align()``` and ```post_align()``` will also work

Count all scalers for 1 second:
```
ct
```

Calculate x-ray flux based on results from `ct` (e.g. pind4):
```
flux(pind4, 100000)
```


Set count time for scalers (including pind4):

```
scaler1.preset_time.put(0.2)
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