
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
