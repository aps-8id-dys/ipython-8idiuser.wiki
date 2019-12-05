
Start Bluesky:
Open any terminal and type 
```
bluesky8IDI
```
![Image1](https://user-images.githubusercontent.com/48140482/70270781-b8a4c600-176a-11ea-8cbd-719917cf7c64.png)
![Image2](https://user-images.githubusercontent.com/48140482/70270781-b8a4c600-176a-11ea-8cbd-719917cf7c64.png)


Show all motors:
```
wa motor
```

Show all counters/scalers:
```
wa counters
```

Move *sam z* (Sample height) to 0.1:
```  
mov samplestage.z 


Scan sample z (height stage):


```
RE(bp.rel_scan([scaler1,lakeshore],samplestage.z,-0.2, 0.4, 21))
```

Here's the (ipython) command to move to the centroid (assuming that scan was successful):

    mov samplestage.z bec.peaks["cen"]["pind4"]

Note: If you look at the console log file, that same command shows up like this:

```
get_ipython().run_line_magic('mov', 'samplestage.z bec.peaks["cen"]["pind4"]')
```


You can put all these actions together with this command:

    RE(lineup_and_center("pind4", samplestage.z, -0.2, 0.4, 21, 0.1))

where that command also lets you set the count time:

```
In [4]: lineup_and_center?                                                                                            
Signature:
lineup_and_center(
    counter,
    motor,
    minus,
    plus,
    npts,
    time_s=0.1,
    peak_factor=4,
    width_factor=0.8,
    _md={},
)
Docstring:
lineup and center a given axis, relative to current position
```
