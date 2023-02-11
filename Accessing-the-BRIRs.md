The BRIRs in this dataset can be used to create virtual surround sound on headphones through BRIR convolution. This requires IR Convolution software that supports true stereo processing such as Equalizer APO. [Configurations for Equalizer APO](https://github.com/ShanonPearce/ASH-Listening-Set/wiki/Equalizer-APO-Configuration) are provided for each room in the dataset and for a range of common speaker configurations. Custom configurations can also be built by modifying existing configurations and selecting BRIRs corresponding to the desired source angles or positions within a room. Refer to the naming convention below to locate individual BRIRs within the dataset.

### Naming convention

The BRIR file names follow the naming convention below.

`BRIR_<Room_ID>_<Position_ID>_<Elevation>_<Azimuth>.WAV`	

Field  | Range | Description
------------- | ------------- | -------------
Room_ID  | From R01 to R30 | Room ID number sorted by date added to the dataset. Refer to the [Room Summary page](https://github.com/ShanonPearce/ASH-Listening-Set/wiki/Room-Summary) for room names and room IDs.
Position_ID  | From P1 to P3 | The ID number of each set of source and listener positions within the room. Applicable to rooms that include multiple positional configurations. Applicable rooms can be identified in the [Measurement Setups page](https://github.com/ShanonPearce/ASH-Listening-Set/wiki/Measurement-Setups).
Elevation | E0 | Elevation angle between source and listener in degrees. 0 corresponds to a point at the same level as the listener.
Azimuth | From A-179 to A180 | Azimuth angle between the source and listener in degrees. Refer to the coordinate system below.


### Coordinate System
The azimuth angles between the source and the listener’s head follow the coordinate system shown in the diagram below. An azimuth of -90 corresponds to a point directly to the left of the listener while an azimuth of 90 corresponds to a point directly to the right of the listener. 

![Azimuths](https://github.com/ShanonPearce/ASH-BRIRs/blob/master/Images/Azimuths.PNG)


### Format
The BRIRs in the `BRIRs` folder are provided as 2 channel WAV files with a sampling rate of 44100Hz and a bit depth of 24 bits per sample. 

## HeSuVi BRIRs

The `HeSuVi_BRIRs` folder contains a set of BRIRs in the format [HeSuVi](https://sourceforge.net/projects/hesuvi/) can read. Refer to the [Equalizer APO Configuration](https://github.com/ShanonPearce/ASH-Listening-Set/wiki/Equalizer-APO-Configuration#hesuvi-configuration) page for usage steps.

The BRIRs in the `HeSuVi_BRIRs\hrir` folder are provided as 14 channel WAV files with a sampling rate of 48000Hz and a bit depth of 24 bits per sample. 

The BRIRs in the `HeSuVi_BRIRs\hrir\44` folder are provided as 14 channel WAV files with a sampling rate of 44100Hz and a bit depth of 24 bits per sample.
