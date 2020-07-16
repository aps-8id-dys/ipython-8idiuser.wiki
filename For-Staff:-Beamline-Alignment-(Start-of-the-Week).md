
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
<img src="https://user-images.githubusercontent.com/48140482/87619125-0b6f3480-c6e1-11ea-9c5d-8c744212b1b8.png" width="1000"><br>
<img src="https://user-images.githubusercontent.com/48140482/87114984-a37ba280-c237-11ea-90fc-3a885574ad57.png" width="1000"><br>


Align si4.hcen and si4.vcen:
```
RE(move_pind4_in())

mov si5.hgap 10000
mov si5.vgap 10000

mov att 2

RE(lup(pind4,si4.hcen,-100,100,41))
RE(lup(pind4,si4.vcen,-100,100,41))
```
<img src="https://user-images.githubusercontent.com/48140482/87117120-513d8000-c23d-11ea-8043-5c9d4d8bef12.png" width="1000"><br>


Align si5.x and si5.z
```
mov si5.hgap 60
mov si5.vgap 80

RE(lup(pind4,si5.x,-0.1,0.1,41))
RE(lup(pind4,si5.z,-0.1,0.1,41))
```
<img src="https://user-images.githubusercontent.com/48140482/87117812-1b999680-c23f-11ea-84c4-ad3a0e4e919f.png" width="1000"><br>


Check flux on `pind4` and conclude the alignment:

(With 1D focusing the flux should be ~ 1.2e10. Don't forget the ~ 3.6 factor from `att 2`)
```
scaler1.preset_time.put(1.0)
RE(sb())
ct
RE(bb())

flux(pind4,3.6*$result_from_ct)/1e10

scaler1.preset_time.put(0.1)
RE(move_pind4_out())
```




