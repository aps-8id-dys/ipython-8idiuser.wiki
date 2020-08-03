### Enter alignment mode:
```
pre_align
```

### Align in x direction
Open the shutter; scan `samx` from -3 mm to 3 mm relative to current position; close the shutter
```
sb; lup samx -3 3 31 0.2; bb;
```

### Run your scan macro
```
qdo UserName_Lambda.do
```


### In case you accidentally closed Matlab:
Open a terminal, type `matlab`;
In the new Matlab window, type `specr`
Look for spec file in `~/spec_data/2020/Aug2020`

### In case you accidentally closed Spec:
Open a terminal, type `spec8IDI`;

### In case you accidentally closed the editor on your macro:
All macros are in: `~/batches/2020/Aug2020`