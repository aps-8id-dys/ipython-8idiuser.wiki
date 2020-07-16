
## Align from 8-ID-A to 8-ID-D

Put pind1 in the beam and set count time in `ct` to 1 second:
```
RE(move_pind1_in())
scaler1.preset_time.put(1) 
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
RE(lup(pind1,foemirror.theta,-30,30,31,1))
```
<img src="https://user-images.githubusercontent.com/48140482/87002270-dc0b7580-c17e-11ea-98ef-d3b41a764710.png" width="600">

### Warning! Use CaQtDM to Move `ta2fine`! Do NOT use Bluesky!
### Minimum Step Size 2 microrad

Set scaler count time to 1 s and check flux on pind1:
(The flux should be 1.0e12 ~ 1.6e12 photon per second)
```
ct 
flux(pind1, $result_from_ct)
```


Offset si1 from center of the beam to avoid scattering from the edge of beam splitter:
```
mov si1.x 0.2
mov si1.hcen 50
```

Move the beam splitter back:
```
movr diamond.x 1.0
```

Set si1 to the right size for 1D focusing
```
mov si1.hgap 60
mov si1.vgap 150
```

Conclude upstream alignment:
```
RE(move_pind1_out())
```

## Align in 8-ID-I


The size of si2 gaps for typical CRL 1D focusing condition is 120 (V) x 20 (H):
```
mov si2.hgap 20
mov si2.vgap 120
```

Align si2.hcen and si2.vcen:
```
RE(move_pind2_in())
RE(lup(pind2,si2.hcen,-100,100,41,0.1))
RE(lup(pind2,si2.vcen,-100,100,41,0.1))
RE(move_pind2_out())
```
<img src="https://user-images.githubusercontent.com/48140482/87619892-d49a1e00-c6e2-11ea-9cd6-ab800c633b31.png" width="1000"><br>


Align si4.hcen and si4.vcen (si4.hgap = 60 μm, si4.vgap = 80 μm):
```
RE(move_pind4_in())

mov si5.hgap 5000
mov si5.vgap 5000

mov att 2

RE(lup(pind4,si4.hcen,-100,100,41,0.1))
RE(lup(pind4,si4.vcen,-100,100,41,0.1))
```
<img src="https://user-images.githubusercontent.com/48140482/87622937-dadfc880-c6e9-11ea-82d4-fdad593c23df.png" width="1000"><br>


Align si5.x and si5.z
```
mov si5.hgap 60
mov si5.vgap 80

RE(lup(pind4,si5.x,-0.1,0.1,41,0.1))
RE(lup(pind4,si5.z,-0.1,0.1,41,0.1))
```
<img src="https://user-images.githubusercontent.com/48140482/87624764-2300ea00-c6ee-11ea-9b30-5637045da02b.png" width="1000"><br>


Check flux on `pind4` and conclude the alignment:

(With 1D focusing the flux should be ~ 1.2e10 in air, and 2.2e10 in full vacuum. 10% variation should be normal. 
Don't forget the ~ 3.6 factor from `att 2`)
```
scaler1.preset_time.put(1.0)
RE(sb())
ct
RE(bb())

flux(pind4,3.6*$result_from_ct)/1e10

scaler1.preset_time.put(0.1)
RE(move_pind4_out())
```




