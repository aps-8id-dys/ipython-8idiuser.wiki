Welcome to the ipython-8idiuser wiki!

## Table of Contents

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

/Users/qzhang234/Desktop/Screen Shot 2019-11-18 at 2.24.27 PM.png


