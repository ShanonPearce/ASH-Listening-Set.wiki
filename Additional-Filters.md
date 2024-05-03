The `Additional_Filters` folder contains a number of optional filters that can be used alongside the provided HpCFs and BRIRs to further optimise and improve listening experiences. In Equalizer APO this can be achieved by adding an additional 'convolution' command in the configuration editor and selecting the desired filter from the `Additional_Filters\FIRs` folder. A set of equivalent Graphic EQ files are also provided in the `Additional_Filters\Graphic_EQ` folder. A description of each filter is provided below. The filters have been categorised as headphone related, room related, or binaural audio related filters.  

## Headphone Related Filters
### Diffuse-Field Target to ASH Over-Ear+On-Ear Target
The filter labelled `Diffuse-Field_Target_to_ASH_Over-Ear+On-Ear_Target` is provided as an optional improvement to the diffuse-field equalisation target. This filter can be used alongside the provided HpCFs and is suitable for over-ear and on-ear headphones. 

### Diffuse-Field Target to ASH In-Ear Target
The filter labelled `Diffuse-Field_Target_to_ASH_In-Ear_Target` is provided as an optional improvement to the diffuse-field equalisation target. This filter can be used alongside the provided HpCFs and is suitable for in-ear headphones. 

### Diffuse-field EQ for Uncalibrated Headphones
The filter labelled `Diffuse-field_EQ_for_Uncalibrated_Headphones` is a generalised equalisation filter that is intended for use with headphones that are not diffuse-field calibrated. Use of this filter will result in a downward slope of approximately 4dB from 20Hz-20kHz. It is not recommended to use this filter alongside the provided HpCFs as the HpCFs will calibrate individual headphones to the diffuse-field target.

### Diffuse-field Target to Harman_Target
The filter labelled `Diffuse-field_Target_to_Harman_Target` can be used to apply an approximation of the Harman headphone target to headphones that are equalised to the diffuse-field target. This will result in an increase of approximately 6dB in the low frequencies and a slight reduction in high frequencies. As the HpCFs in this dataset aim to equalise headphones to the diffuse-field target, this filter can be used in conjunction with a HpCF to equalise a headphone to the Harman target. It is not recommended to use this filter alongside the BRIRs as a similar room target curve has already been applied to the BRIRs. 

### Low Frequency Roll-off Compensation
The filter labelled `Low_Frequency_Roll-off_Compensation` is a generalised equalisation filter that is suitable for headphones that are lacking in Sub-bass. The purpose of this filter is to compensate the low frequency roll-off that is typically present below 100Hz in many headphones. Use of this filter will result in a gain of approximately 4dB at 20Hz. This filter can be used alongside the provided HpCFs.

## Room Related Filters

### Room Target Inverse
The filter labelled `Room_Target_Inverse` is an inverse filter that can be used to remove the smooth downward slope that was applied to the BRIRs. Use of this filter will result in a flat room response. This filter is recommended for headphones that are equalised to the Harman target curve or for users intending to apply their own preferred room target curve.

## Binaural Audio Related Filters

### Headphone Pinna Compensation for Binaural Audio
The filter labelled `Headphone_Pinna_Compensation_for_Binaural_Audio` is a compensation filter that can be used to remove the spectral colouration introduced by the listener's pinna during binaural reproduction on headphones. This filter can be used to improve compatibility of binaural audio signals (such as binaural recordings or 3D audio simulations) with on-ear and over-ear headphones. This is not required for in-ear headphones due to differences in pinna interaction. This filter can be used alongside any of the provided HpCFs however it is not recommended for use with the BRIRs in this dataset as the BRIRs have already been equalised with this filter. 

### KU 100 Dummy Head Compensation
The filter labelled `KU_100_Dummy_Head_Compensation` is a compensation filter that can be used to compensate high frequency roll off in binaural recordings and measurements of the Neumann KU 100 dummy head. This filter is not recommended for use with the BRIRs in this dataset as the KU 100 BRIRs have already been equalised with this filter. The filter is intended for general use with KU 100 binaural recordings and measurements.