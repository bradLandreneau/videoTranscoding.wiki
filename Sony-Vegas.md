Sony Vegas, now known as just Vegas due to being acquired by Magix, can be used to edit and render video and music.  Vegas Is a very powerful tool and can be likened to the Photoshop of the video editing world.  Scripting in Vegas is fairly common, but in order for a script to utilize a .dll a few things have to be created.  

First,  you create your script.  The script will be in C# and will use the ScriptPortal.dll found in the Script Menu of Vegas.  This Script Menu is typically found in:
    
    C:\Program Files\VEGAS\Your Vegas Version\Script Menu

In order to use the ScripPortal.dll, in Visual studio select Project --> Add Reference --> Browse, then navigate to the Script Menu and select the ScriptPortal.dll.  Once this is included, you can create your .cs script.  

####Hello World Vegas Script
A Vegas script does not have a main function.  Instead, a public Class named EntryPoint is used.  A FromVegas method is then created that will contain method calls located in your DLL.  Your .cs Vegas script should look like this:

    using ScriptPortal.Vegas;
    using yourPersonalDLL;
    using System;
    using System.Windows.Forms;
    using System.IO;
   

    public class EntryPoint : SharedEntryPoint
    {
        public override void FromVegas(Vegas myVegas)
        {
            try
            {
                base.FromVegas(myVegas);
                //Your methods from .dll go here
            }
            catch (Exception ex)
            {
                MessageBox.Show(ex.Message);
            } 
        }
    }