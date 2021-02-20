This is a little GUI that facilitates text-to-speech alignment. The idea is to manually select segments from the audio and align them with parts of the transcript. This helps when long silences or noise are messing up the forced alignment. You can also correct the transcript while you are aligning. 
This version is for **MacOS**, tested under MacOS Big Sur (to use with windows you need workarounds for the penn aligner, e.g. using cygwin and python 2). You can also integrate different aligners by changing the aligner function (this is not ready). Also: this is my own private (and messy) tool, so use with caution. 

Left click then right click to select a segment

Click the green play button to play the audio
Click the blue play button to play the selected segment

Select words from the listbox on the right

Click align to align the selected audio and text

change the text and click update to adjust the transcript

Click file save to save or load to get previous progress

