Research into binaural simulations has shown that spectral colouration has the largest impact on the plausibility of binaural simulations [1]. One source of spectral colouration is the headphones used for binaural reproduction. A common design goal for headphone calibration is the diffuse-field target which minimises spectral colouration of stereo signals on headphones. Binaural measurements that have been diffuse-field equalised will be compatible with these types of headphones. 

Although diffuse-field calibrated headphones are common, differences in frequency responses of different headphones are considerably large [2], [3], [4]. Individual headphone equalisation is therefore recommended to compensate for undesired spectral colouration introduced by the headphones and to remove the differences in frequency responses. As the binaural measurements in this dataset are diffuse-field equalised, headphones should be equalised to the diffuse-field target for compatibility in terms of timbral quality.

This dataset includes headphone correction filters (HpCFs) for a wide range of commonly used headphones. The filters can be used to equalise individual headphones to the diffuse-field target response and compensate for undesired spectral colouration introduced by the headphones. 


## Headphones
The dataset includes headphones from a wide range of headphone manufacturers including AKG, Audeze, Audio-Technica, Beyerdynamic, HiFiMAN, & Sennheiser, among many others. Headphone types supported include over-ear, in-ear, and on-ear headphones.

The complete list of headphones is found in the [`HpCFs\FIRs`](https://github.com/ShanonPearce/ASH-Listening-Set/tree/main/HpCFs/FIRs) directory. 

## FIR Filters

### Filter Type and Format
The FIR HpCFs are minimum-phase finite impulse response (FIR) filters with a filter length of 1024. They are provided as single channel WAV files with a sampling rate of 44100Hz and a bit depth of 24 bits per sample.

### Location
The FIR HpCFs are located within the `HpCFs\FIRs` folder. 

### Usage
The FIR filters can be used to correct the frequency response of the listener's headphones by convolving an audio stream with a HpCF. This requires IR Convolution software such as Equalizer APO. 

A sample Equalizer APO configuration is provided below. A set of HpCF convolution templates for Equalizer APO are also provided in the `E-APO_Configs` folder.

```
Channel: all

Convolution: ..\HpCFs\FIRs\Sennheiser\HpCF_Sennheiser_HD599__Average.wav
```

## Graphic EQ Filters

### Filter Type and Format
The Graphic EQ HpCFs are graphic equalizer filters with a total of 127 frequency bands. They are provided as txt files in the following format:

```
GraphicEQ: 20 0; 21 0; 22 0; 23 0; 24 0; 26 0; 27 0; 29 0; 30 0; 32 0; 34 0; 36 0; 38 0; 40 0; 43 0; 45 0; 48 0; 50 0; 53 0; 56 0; 59 0; 63 0; 66 0; 70 0; 74 0; 78 0; 83 0; 87 0; 92 0; 97 0; 103 0; 109 0; 115 0; 121 0; 128 0; 136 0; 143 0; 151 0; 160 0; 169 0; 178 0; 188 0; 199 0; 210 0; 222 0; 235 0; 248 0; 262 0; 277 0; 292 0; 309 0; 326 0; 345 0; 364 0; 385 0; 406 0; 429 0; 453 0; 479 0; 506 0; 534 0; 565 0; 596 0; 630 0; 665 0; 703 0; 743 0; 784 0; 829 0; 875 0; 924 0; 977 0; 1032 0; 1090 0; 1151 0; 1216 0; 1284 0; 1357 0; 1433 0; 1514 0; 1599 0; 1689 0; 1784 0; 1885 0; 1991 0; 2103 0; 2221 0; 2347 0; 2479 0; 2618 0; 2766 0; 2921 0; 3086 0; 3260 0; 3443 0; 3637 0; 3842 0; 4058 0; 4287 0; 4528 0; 4783 0; 5052 0; 5337 0; 5637 0; 5955 0; 6290 0; 6644 0; 7018 0; 7414 0; 7831 0; 8272 0; 8738 0; 9230 0; 9749 0; 10298 0; 10878 0; 11490 0; 12137 0; 12821 0; 13543 0; 14305 0; 15110 0; 15961 0; 16860 0; 17809 0; 18812 0; 19871 0
```
The Graphic EQ HpCFs are in the same format as `graphic equalizer with variable bands` configurations in Equalizer APO as well as AutoEq filters, making them compatible with Equalizer APO, HeSuVi, and [Wavelet](https://pittvandewitt.github.io/Wavelet/Import/).

### Location
The Graphic EQ HpCFs are located within the `HpCFs\Graphic_EQ` folder. 

### Usage
The Graphic EQ Filters can be used in Equalizer APO by adding an 'Include' command and selecting the desired filter, as per below example.

```
Include: ..\ASH-Listening-Set\HpCFs\Graphic_EQ\1MORE\HpCF_1MORE_Quad_Driver__Average.txt
```

## Naming Convention

The HpCF file names follow the naming convention below.

`HpCF_<manufacturer>_<headphone_model>__<alternative>`	

Alternative HpCFs are included for headphones that were measured in multiple datasets. An alternative HpCF is provided for each headphone measurement sample and is indicated by `Sample_A` to `Sample_Z` in the `alternative` field. Averaged HpCFs are provided for each applicable headphone and are indicated by `Average` in the `alternative` field. Magnitude response plots are also provided for each HpCF to allow for easy comparison of different alternatives.



## Compatibility Filters
Filters for compatibility with in-ear headphones are provided in the `Compatibility_Filters` folder. The filter labelled `Compatibility_In-Ear_Headphones` should be used with in-ear headphones to provide compatibility with the BRIRs. A compatibility filter is not required for over-ear or on-ear headphones as the BRIRs in this dataset have already been calibrated for over-ear and on-ear headphones through equalisation.

## Additional Filters
The `Additional_Filters` folder contains a number of optional filters that can be used to further improve listening experiences. The filters can be used alongside any of the individual HpCFs and BRIRs. More information can be found [`here`](https://github.com/ShanonPearce/ASH-Listening-Set/wiki/Additional-Filters).   

## Measurements
The HpCFs in this dataset were created using headphone impulse responses and frequency response plots from multiple data sources including HRIR datasets [5], [6], headphone measurement databases [7], [8], and personal headphone measurements.

## References

[1] Lindau, A.; Hohn, T. and Weinzierl, S.: "Binaural resynthesis for comparative studies of acoustical environments.", Proc. of the 122nd AES Conv., Vienna, preprint no. 7032, 2007 

[2] Sank, J. R.: "Improved Real-Ear Tests for Stereophones.", J. Audio Eng. Soc., 28(4), pp. 206-218, 1980

[3] Theile, G.: "On the Standardization of the Frequency Response of High-Quality Studio Headphones.", J. Audio Eng. Soc.,
34(12), pp. 956-969, 1986

[4] Møller, H. et al.: "Design Criteria for Headphones.", J. Audio Eng. Soc., 43(4), pp. 218-232, 1995 

[5] B. Fabian, “The FABIAN head-related transfer function data base”, depositonce, 2017 [Dataset]. Available: https://doi.org/10.14279/depositonce-5718

[6] B. Bernschutz, "Spherical Far-Field HRIR Compilation of the Neumann KU100", th-koeln, 2015 [Online]. Available: http://audiogroup.web.th-koeln.de/ku100hrir.html

[7] "measurements", DIY-Audio-Heaven, 2020. [Online]. Available: https://diyaudioheaven.wordpress.com/headphones/measurements

[8] "Device measurement reports", reference-audio-analyzer, 2020. [Online]. Available: https://reference-audio-analyzer.pro/en/report.php