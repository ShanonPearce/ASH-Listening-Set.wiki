
This impulse response dataset can be used with Equalizer APO, an Audio Processing Object (APO) for Windows featuring convolution capabilities. Instructions on how to configure Equalizer APO to use the impulse responses for headphone correction and room simulation are provided below. 

## Installation steps
1. Download [Equalizer APO](http://sourceforge.net/projects/equalizerapo). 
2. Follow the Equalizer APO [installation tutorial](https://sourceforge.net/p/equalizerapo/wiki/Documentation/#installation-tutorial).
3. Download the latest release of the [ASH Listening Set](https://github.com/ShanonPearce/ASH-Listening-Set/releases/latest) and extract the `ASH-Listening-Set` folder to the location of your choice. Alternatively, clone the GitHub repository to your computer.
4. Set your sound device's default format to 44100Hz under the properties of your playback device. In Windows 10 the playback device settings can be found in `Settings -> System -> Sound -> Sound control panel`.

  

## Configuration steps
### Clipping Prevention
1. In the configuration editor, add a `Preamp` to your `config.txt` file to reduce any clipping that may result from the convolution. The dB value required varies depending on the speaker configuration and filters selected. The analysis panel may be used to identify potential clipping. Alternatively, the [Peace interface](https://sourceforge.net/projects/peace-equalizer-apo-extension/) may be used to adjust pre-amplification as it offers automatic clipping prevention. 
### Headphone Correction
2. Add a new `convolution` command to your `config.txt` file, then navigate to the `HpCFs\FIRs` folder and select the desired HpCF WAV file for headphone correction. Refer to the [HpCF page](https://github.com/ShanonPearce/ASH-Listening-Set/wiki/Headphone-Correction-Filters) for more information. 
3. A compatibility filter will also be required if you are using in-ear headphones with the BRIRs. Add a new convolution command, then navigate to the `Compatibility_Filters` folder and select the 'Compatibility_In-Ear_Headphones' WAV file. A compatibility filter is not required for circumaural (over-ear) or on-ear headphones. 
4. Alternatively for steps 2 and 3, include a HpCF convolution template and modify it by selecting the desired HpCF WAV file. 
### Binaural Room Simulation
5. Add a new `Include` control to your `config.txt` file, then navigate to the `E-APO_Configs` folder and select a BRIR convolution configuration file for binaural room simulation. A set of BRIR convolution configuration files are included in the dataset for each [room](https://github.com/ShanonPearce/ASH-Listening-Set/wiki/Room-Summary) and for a range of common speaker configurations.


![Sample config.txt in the configuration editor](https://github.com/ShanonPearce/ASH-Listening-Set/blob/main/Wiki-Images/E-APO%20Sample.PNG)
Sample config.txt in the configuration editor

## HeSuVi Configuration

The BRIRs in this dataset can also be used with [HeSuVi](https://sourceforge.net/projects/hesuvi/), a headphone surround virtualization tool for Equalizer APO. The BRIRs located in the `HeSuVi_BRIRs` folder are provided in the format HeSuVi can read. The below steps can be followed as an alternative to using the provided BRIR convolution configuration files.
1. If using HeSuVi for the first time, follow the installation and usage steps outlined in the [HeSuVi Wiki](https://sourceforge.net/p/hesuvi/wiki/Help/)
1. Navigate to the `ASH-Listening-Set\HeSuVi_BRIRs` folder and copy the `hrir` folder into the HeSuVi installation folder (usually located at: C:\Program Files\EqualizerAPO\config\HeSuVi).
2. Open HeSuVi and the rooms will be listed under the `Common HRIRs` section as per the screenshot below.
3. If using one of the equaliser presets included in HeSuVi, it is recommended to also use the provided `Room_Target_Inverse.wav` filter as the room target curve applied to the BRIRs may result in excessive low frequency boost when paired with other headphone EQ methods. Add a new `convolution` command to your `config.txt` file, then navigate to the `Additional_Filters` folder and select the `Room_Target_Inverse.wav` filter.

![Selecting BRIRs in HeSuVi](https://github.com/ShanonPearce/ASH-Listening-Set/blob/main/Wiki-Images/HeSuVI%20Sample.png)


## Troubleshooting
* The BRIRs, HpCFs, compatibility filters, and additional filters are sampled at 44100Hz so the sample rate of the playback device must be set to 44100Hz. The sample rate of the device must match the sample rate of the filter. The HeSuVi BRIRs are provided in both 44100Hz and 48000Hz sampling rates.

* If your audio device does not support a 7.1 surround channel configuration, a virtual audio device such as [VB-Audio Virtual Cable](https://www.vb-audio.com/Cable/index.htm) or [Voicemeeter](https://www.vb-audio.com/Voicemeeter/index.htm) can be used for audio processing in place of your regular audio playback device. Equalizer APO can be installed on the virtual audio device which can be configured for 7.1 audio, and the output of the virtual audio device can be sent to your regular audio playback device.

* Ensure that the BRIRs are at the correct relative path. The 'E-APO_Configs' folder and the 'BRIRs' folder must be located in the same folder for the files to be read by the E-APO configurations.

* The convolution, pre-amplification, and include commands can be placed in any order.

* To assist with pre-amplification, the table below lists the approximate gains that the various IRs in the dataset apply to the low frequencies, which is the region where clipping is most likely to occur.

IR | Approximate gain
------------- | -------------
BRIRs (2.0 configuration) | +18dB
BRIRs (5.1 configuration) | +27dB
BRIRs (7.1 configuration with 2.0 audio stream) | +18dB
BRIRs (7.1 configuration with 7.1 audio stream) | +31dB
HpCFs | -6dB
In-ear headphones compatibility filter | -4dB
Improved Diffuse-Field EQ filter | 0dB