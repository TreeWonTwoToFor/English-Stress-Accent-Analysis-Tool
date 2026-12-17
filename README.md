# English-Stress-Accent-Analysis-Tool
English Stress Accent Analysis Tool (or ESAAT), is a tool which takes in an audio file, along with a transcript of the spoken English in the audio file, and will return details to the user about qualities about their spoken English.

Here is an example of how audio files are split up into specific words
![Example plot output image](./README-images/america_plot.png "audio plots")

# Installation Process
To install and use ESAAT, you are going to need a conda envrionment, as well as Python3.13 for all of the dependencies. I'd recommend using conda to install the Montreal Forced Aligner using the instructions on their website, then using pip through a virtual environment to install all of the other libraries. 

# Used libraries
* The Montreal Forced Aligner (MFA) is also used for detecting phoneme boundaries
* librosa for sound analysis
* whisperx for syncing up transcriptions to the audio. 
* syllabify for identifying syllables + stress accent pattern
* General utility Libraries
  * pathlib, tgt, numpy, matplotlib
