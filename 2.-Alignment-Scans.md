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

