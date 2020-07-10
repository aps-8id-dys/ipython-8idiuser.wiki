
Put pind1 in the beam:
```
RE(move_pind1_in())
```

Move the beam splitter out of the beam:
```
mov si1.x 0.0
movr diamond.x -1.0
```

Open up si1 and move to center so that full beam comes through:
```
mov si1.hgap 250
mov si1.vgap 250 
mov si1.hcen 0
```

Scan white beam mirror in 8-ID-A (set count time to 1 s):
```
RE(lup(pind1,foemirror.theta,-30,30,30))
```
<img src="https://user-images.githubusercontent.com/48140482/87002270-dc0b7580-c17e-11ea-98ef-d3b41a764710.png" width="600">

### Warning! Use EPICS to Move `ta2fine`! Do NOT use Bluesky!
### Minimum Step Size 2 microrad

Set scaler count time to 1 s and check flux on pind1
```
scaler1.preset_time.put(1) 
ct 
flux(pind1, $count_rate)
```
The flux should be 1.0 ~ 1.6x10^12 photon per second