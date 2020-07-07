## Start Bluesky

`cd ~/.ipython-bluesky/user/${Name_of_Cycle}/${Name_of_User_Data_Folder}/`

`bluesky8IDI`

![image](https://user-images.githubusercontent.com/48140482/83467893-d49ad300-a440-11ea-924d-27f5740209c4.png)
![image](https://user-images.githubusercontent.com/48140482/83465393-67377400-a439-11ea-8826-6a92023eb6a5.png)

## Enter Alignment Mode

`pre_align()` 
This command moves the pin diode into the beam. Needs to be done only once. 
The diode is in front of the detector so make sure to run `post_align()` before using the detector.

## Move X Stage to the Center of the Scan (For Example At 0)

`mov samplestage.x 0`

## Align Stage in X Using Default Values

`RE(align_x())` 

![image](https://user-images.githubusercontent.com/48140482/83465940-29d3e600-a43b-11ea-8935-bd47925117a6.png)



## Align Stage in X Using Customized Values 

`RE(align_x(pos_start=-1, pos_stop=1, num_pts=61))` 

![image](https://user-images.githubusercontent.com/48140482/83466627-48d37780-a43d-11ea-8026-6ee200723c86.png)
![image](https://user-images.githubusercontent.com/48140482/83466628-4a04a480-a43d-11ea-95fe-d4d487782149.png)

If the graph is not closed, the next scan will be plotted on top of the first one if the same motor is used.
If the graph is closed, the next scan will automatically open a new graph.

Use `align_x??` to show the source code including the full path and default values

![image](https://user-images.githubusercontent.com/48140482/83466712-8d5f1300-a43d-11ea-9454-ea5ec79a6bba.png)

## Align Stage in Z Using Default Values

`mov samplestage.z 0`

`RE(align_z())` 

## Finish Alignment and Enter Acquisition Mode

`post_align()` (Only once)

## Load Bluesky Plan

`%run -m bp_${Name_of_User}` (Run it every time `bp_${Name_of_User}.py` is changed)

![image](https://user-images.githubusercontent.com/48140482/83468107-6e628000-a441-11ea-94dc-4288dfc1b175.png)

## Run the Scan Defined in the Bluesky Plan

![image](https://user-images.githubusercontent.com/48140482/83469009-18430c00-a444-11ea-9364-af8a4d57fc6a.png)

