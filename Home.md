Welcome to the ipython-8idiuser wiki!

## Table of Contents

* [Cheat Sheet](https://github.com/aps-8id-trr/ipython-8idiuser/wiki/Cheat-Sheet)
* [Fly Scans](https://github.com/aps-8id-trr/ipython-8idiuser/wiki/Fly-Scan)

### Other Notes

Here's a command to scan the sample *z* axis (so that we can line things up):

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

Test adding image:
![image](https://user-images.githubusercontent.com/48140482/70269254-a37a6800-1767-11ea-934c-fa9e93f34476.png)


