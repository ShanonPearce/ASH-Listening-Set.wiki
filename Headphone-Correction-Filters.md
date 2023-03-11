Research into binaural simulations has shown that spectral colouration has the largest impact on the plausibility of binaural simulations [1]. One source of spectral colouration is the headphones used for binaural reproduction. A common design goal for headphone calibration is the diffuse-field target which minimises spectral colouration of stereo signals on headphones. Binaural measurements that have been diffuse-field equalised will be compatible with these types of headphones. 

Although diffuse-field calibrated headphones are common, differences in frequency responses of different headphones are considerably large [2], [3], [4]. Individual headphone equalisation is therefore recommended to compensate for undesired spectral colouration introduced by the headphones and to remove the differences in frequency responses. As the binaural measurements in this dataset are diffuse-field equalised, headphones should be equalised to the diffuse-field target for compatibility in terms of timbral quality.

This dataset includes headphone correction filters (HpCFs) for a wide range of commonly used headphones. The filters can be used to equalise individual headphones to the diffuse-field target response and compensate for undesired spectral colouration introduced by the headphones. 


### Headphones
The dataset includes headphones from a wide range of headphone manufacturers including AKG, Audeze, Audio-Technica, Beyerdynamic, HiFiMAN, & Sennheiser, among many others. Headphone types supported include circumaural, in-ear, and on-ear headphones.

The complete list of headphones is found in the [`HpCFs\FIRs`](https://github.com/ShanonPearce/ASH-Listening-Set/tree/main/HpCFs/FIRs) directory. 

### Filter Type
The HpCFs are minimum-phase FIRs with a filter length of 1024.

### Format
The HpCFs are provided as single channel WAV files with a sampling rate of 44100Hz and a bit depth of 24 bits per sample.

### Usage
The HpCFs can be used to correct the frequency response of the listener's headphones by convolving an audio stream with a HpCF. This requires IR Convolution software such as Equalizer APO. 

A sample Equalizer APO configuration is provided below. A set of HpCF convolution templates for Equalizer APO are also provided in the `E-APO_Configs` folder.

```
Channel: all

Convolution: ..\HpCFs\FIRs\HpCF_<selected_headphone>.wav
```




### Naming Convention

The HpCF file names follow the naming convention below.

`HpCF_<manufacturer>_<headphone_model>_<alternative>.WAV`	

Alternative HpCFs are included for headphones that were measured in multiple datasets and are indicated by a letter from A to Z in the `alternative` field. Averaged HpCFs are provided for each applicable headphone and are indicated by `_Avg` in the `alternative` field. Magnitude response plots are also provided for each HpCF to allow for easy comparison of different alternatives.



### Compatibility Filters
Filters for compatibility with in-ear headphones are provided in the `Compatibility_Filters` folder. The filter labelled `Compatibility_In-Ear_Headphones` should be used with in-ear headphones to provide compatibility with the BRIRs. A compatibility filter is not required for circumaural (over-ear) or on-ear headphones as the BRIRs in this dataset have already been made compatible with circumaural and on-ear headphones through equalisation.

### Additional Filters
The `Additional_Filters` folder contains a number of optional filters that can be used to further improve listening experiences. A description of each filter is provided below. The below filters can be used alongside any of the individual HpCFs and BRIRs. In Equalizer APO this can be achieved by adding an additional 'convolution' command in the configuration editor and navigating to the desired filter.  

* The filter labelled `Improved_Diffuse-Field_EQ` is provided as an optional improvement to the diffuse-field equalisation target and is suitable for all headphones. 

* The filter labelled `Diffuse-field_EQ_for_Uncalibrated_Headphones` is a generalised equalisation filter that is suitable for use with headphones that are not diffuse-field calibrated. This filter is suitable for many in-ear headphones. Use of this filter will result in a downward slope of approximately 7dB from 20Hz-20kHz.

* The filter labelled `Room_Target_Inverse` is an inverse filter that can be used to remove the smooth downward slope that was applied to the rooms. This filter is recommended for headphones that are equalised to the Harman target curve or for users intending to apply their own preferred room target curve.

* The filter labelled `Diffuse-field_Target_to_Harman_Target` is a filter that will apply an approximation of the Harman headphone target to headphones that are equalised to the diffuse-field target. This will result in an increase of approximately 6dB in the low frequencies and a slight reduction in high frequencies. As the HpCFs in this dataset equalise headphones to the diffuse-field target, this filter can be used in conjunction with a HpCF to equalise a headphone to the Harman target. It is not recommended to use this filter alongside the BRIRs as the BRIRs already have a similar curve applied to them. 

* The filter labelled `Low_Frequency_Roll-off_Compensation` is a generalised equalisation filter that is suitable for use with most headphone models. The purpose of this filter is to compensate the low frequency roll-off that is typically present below 100Hz in many headphones. Use of this filter will result in a gain of approximately 4dB at 20Hz.

### Measurements
The HpCFs in this dataset were created using headphone impulse responses and frequency response plots from multiple data sources including HRIR datasets [5], [6], headphone measurement databases [7], [8], and personal headphone measurements.

### References

[1] Lindau, A.; Hohn, T. and Weinzierl, S.: "Binaural resynthesis for comparative studies of acoustical environments.", Proc. of the 122nd AES Conv., Vienna, preprint no. 7032, 2007 

[2] Sank, J. R.: "Improved Real-Ear Tests for Stereophones.", J. Audio Eng. Soc., 28(4), pp. 206-218, 1980

[3] Theile, G.: "On the Standardization of the Frequency Response of High-Quality Studio Headphones.", J. Audio Eng. Soc.,
34(12), pp. 956-969, 1986

[4] Møller, H. et al.: "Design Criteria for Headphones.", J. Audio Eng. Soc., 43(4), pp. 218-232, 1995 

[5] B. Fabian, “The FABIAN head-related transfer function data base,” depositonce, 2017 [Dataset]. Available: https://doi.org/10.14279/depositonce-5718

[6] B. Bernschutz, "Spherical Far-Field HRIR Compilation of the Neumann KU100," th-koeln, 2015 [Online]. Available: http://audiogroup.web.th-koeln.de/ku100hrir.html

[7] "measurements", DIY-Audio-Heaven, 2020. [Online]. Available: https://diyaudioheaven.wordpress.com/headphones/measurements

[8] "Device measurement reports", reference-audio-analyzer, 2020. [Online]. Available: https://reference-audio-analyzer.pro/en/report.php