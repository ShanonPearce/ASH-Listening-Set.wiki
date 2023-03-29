The `Additional_Filters` folder contains a number of optional filters that can be used to further improve listening experiences. The filters can be used alongside any of the individual HpCFs and BRIRs. In Equalizer APO this can be achieved by adding an additional 'convolution' command in the configuration editor and navigating to the desired filter. A description of each filter is provided below.   

### Improved Diffuse-Field EQ
The filter labelled `Improved_Diffuse-Field_EQ` is provided as an optional improvement to the diffuse-field equalisation target and is suitable for all headphones. 

### Diffuse-field EQ for Uncalibrated Headphones
The filter labelled `Diffuse-field_EQ_for_Uncalibrated_Headphones` is a generalised equalisation filter that is intended for use with headphones that are not diffuse-field calibrated. This filter is suitable for many in-ear headphones. Use of this filter will result in a downward slope of approximately 7dB from 20Hz-20kHz.

### Room Target Inverse
The filter labelled `Room_Target_Inverse` is an inverse filter that can be used to remove the smooth downward slope that was applied to the rooms. This filter is recommended for headphones that are equalised to the Harman target curve or for users intending to apply their own preferred room target curve.

### Diffuse-field Target to Harman_Target
The filter labelled `Diffuse-field_Target_to_Harman_Target` can be used to apply an approximation of the Harman headphone target to headphones that are equalised to the diffuse-field target. This will result in an increase of approximately 6dB in the low frequencies and a slight reduction in high frequencies. As the HpCFs in this dataset equalise headphones to the diffuse-field target, this filter can be used in conjunction with a HpCF to equalise a headphone to the Harman target. It is not recommended to use this filter alongside the BRIRs as the BRIRs already have a similar curve applied to them. 

### Low Frequency Roll-off Compensation
The filter labelled `Low_Frequency_Roll-off_Compensation` is a generalised equalisation filter that is suitable for use with most headphone models. The purpose of this filter is to compensate the low frequency roll-off that is typically present below 100Hz in many headphones. Use of this filter will result in a gain of approximately 4dB at 20Hz.
