[ExifTool](http://www.sno.phy.queensu.ca/~phil/exiftool/), created by [Phil Harvey](http://www.sno.phy.queensu.ca/~phil/exiftool/), is a great exif data parser.  ExifTool quickly lists detailed exif data regarding a picture or video file.  There are a plethora of options for ExifTool which can be found by clicking on the links above.  The below command is a quick way to gather information which can eventually be redirected to stdout in your programming language of choice.  Add ExifTool to your PATH for ease of use!

##ExifTool Options
    -j    --> Use for JSON output instead of plain-text

##Using ExifTool
ExifTool is simple to use.  In the command line, navigate to the directory that contains the video or picture you wish to gather data of and type the following:  

    exiftool inputFileName

If you wish for the exif data to be in JSON format:

    exiftool -j inputFileName



