FFMpeg is a powerful video editing tool.  For more information on FFMpeg, click [here.](https://ffmpeg.org/)

For ease of use, add FFMpeg to your %PATH! Note that there are a lot of different ways/options to run video through FFMpeg. The following commands work well for what I need.  

##FFMpeg Options 
More detailed options and commands can be found directly from [FFMpeg](https://ffmpeg.org/).  

    -i      --> input video  
    -c:v    --> choice of codec  
    -b:v    --> choice of bitrate  
    -vf     --> video filter (in the command below, we are drawing text on the screen)  
    -bsf:v  --> bitsream filter used for lossless conversion from .mp4 to .ts and vice versa. 


In the following examples, in the case where the extension type doesn't matter, no extension was provided to the input or output file names!

##Add timestamp to video
 
Make sure that the fontfile is in the directory that you are running ffmpeg from!  If you do not want to have the fontfile in the same directory, put the path to the fontfile after "fontfile=".  ("fontfile=/Windows/Fonts/yourFontName)  I left this all on one line for easy copy/paste.  
   

    ffmpeg -i inputFileName -c:v h264_qsv -b:v 4000k -vf drawtext="fontfile=arial.ttf: timecode='11\:11\:09\:00': rate=29.97: text='sample text\:': fontsize=72:fontcolor='white':x=100: y=50: box=1: boxcolor=0x000000AA" outputFileName

##Convert .mp4 to .ts
This results in a lossless conversion. Note that the file size will be larger than the .mp4 format.  The -bsf:v option is paired with h264_mp4toannexb.  The h264_mp4toannexb option results in lossless conversion from .mp4 to .ts, and vice versa.  This option is used again when we convert from .ts back to .mp4.
    
    ffmpeg -i inputFileName.mp4 -c copy -bsf:v h264_mp4toannexb outputFileName.ts

##Concatenate .ts files
For concatenation, there are a few approaches.  The first thing you need to do is make sure that your video files are in a .ts container/format.  Then, you can either list each file you wish to concatenate in a text document, or you can build a string in your language of choice that looks like the following: 

>"concat:inputFile1.ts|inputFile2.ts|inputfile3.ts|...|inputFileN.ts"

The full FFMpeg command that I use for concatenation looks as follows: 

    ffmpeg -i "concat:inputFile1.ts|inputFile2.ts|inputfile3.ts|...|inputFileN.ts" -c copy outputFileName.ts

##Convert .ts to .mp4
I found it easier to first concatenate all the separate .ts files together into one, large .ts file, then convert to .mp4.  
     
    ffmpeg -i inputFileName.ts -c copy -bsf:v h264_mp4toannexb outputFileName.mp4

##Convert .mts to .mp4, change resolution to 720p, and add DTS

     ffmpeg.exe -i original6Min.MTS -c:v h264_qsv -s 1280x720 -vf drawtext="fontfile=arial.ttf: timecode='11\:11\:09\:00': rate=29.97: text='sample text\:': fontsize=72:fontcolor='white':x=100: y=50: box=1: boxcolor=0x000000AA" convertToMP4and720andDTS.mp4

##Segmenting Video into separate videos based on GOP start/end
If you wish to separate a single, large video into smaller segments, use this command.  Note, that a GOP is typically no longer than 10 seconds, so if you have a very long video, you will get hundreds, if not thousands, of small segments.  This can be useful for parallel transcoding/processing.  
   
     ffmpeg.exe -i inputVideo -vcodec copy -acodec copy -f segment -copyts -muxdelay 0 -segment_list out.m3u8 out%d.ts

The out.m3u8 is a manifest file that is created when you split the video into smaller .ts files.  The manifest is a text file and will contain information including the name of the .ts file and when said .ts file should be played.  The out%d.ts is the naming convention for each segmented .ts file that is created.  So, if you have hundreds of videos, it would be best to change out%d.ts to out%4d.ts.