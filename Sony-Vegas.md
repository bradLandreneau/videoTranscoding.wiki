Sony Vegas, now known as just Vegas due to being acquired by Magix, can be used to edit and render video and music.  Vegas Is a very powerful tool and can be likened to the Photoshop of the video editing world.  Scripting in Vegas is fairly common, but in order for a script to utilize a .dll a few things have to be created.  

First,  you create your script.  The script will be in C# and will use the ScriptPortal.dll found in the Script Menu of Vegas.  This Script Menu is typically found in:
    
    C:\Program Files\VEGAS\Your Vegas Version\Script Menu

In order to use the ScripPortal.dll, in Visual studio select Project --> Add Reference --> Browse, then navigate to the Script Menu and select the ScriptPortal.dll.  Once this is included, you must create a config file for Vegas to recognize that you are utilizing a DLL.  This config file is in XML and is named YourScriptName.cs.config.  This config file should look like this:

    <ScriptSettings>
      <AssemblyReference resolver="local">YourLibraryName.dll</AssemblyReference>
    </ScriptSettings>

Once you have your .cs.config file created, you can then create your script/library.  Your library will have to use the ScriptPortal.dll, so go ahead and add that reference.  You can also go ahead and setup your namespace for your library.  For the sake of simplicity, I typically name the library and the namespace the same thing.  Your library will look something like this: 
  
    using ScriptPortal.Vegas;
    using Microsoft.Win32;
    using System;
    using System.IO;
    using System.Linq;

    namespace YourLibraryName
    {
        public abstract class SharedEntryPoint
        {
            Vegas myVegas;
        
            public virtual void FromVegas(Vegas vegas)
            {
                myVegas = vegas;
            }

            public void testMessage()
            {
                MessageBox.Show("Message from function in your library!");
            }
        }
    }

Once you have created your library, build it and a DLL will be created inside your solutions bin directory.  Once you have built your DLL, you can copy your DLL, your .cs script, and your .cs.config file into the Vegas Script menu.  After this, your script should be able to run through Vegas!

###Hello World Vegas Script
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
                
                //Your methods from .dll go here, like the testMessage() method created in the library example above.
            }
            catch (Exception ex)
            {
                MessageBox.Show(ex.Message);
            } 
        }
    }