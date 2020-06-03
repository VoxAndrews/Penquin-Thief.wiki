# Style Guide
The Style Guide is a short guide outlining the various methods that will be used to create assets for this project. It gives a Guide as to how assets should be exported, textured, imported and so on, allowing us to refer to this Guide if we are ever stuck on what to do.

_**NOTE:**_ Some sections of this Style Guide are subject to change

## 3D Modelling
### UV MAPS:
* _**What Resolution should our UV Maps be Exported as:**_
    * This will help to dictate what the final Resolution of our game textures will be.

### 3D MODEL SCALING:
* _**What Scale should 3D Models follow:**_
    * Make sure your _**WORKING UNITS**_ are set correctly to _**METERS**_ before you start modelling (Refer to [EXPORTING 3D MODELS](https://github.com/Maige12/Penquin-Thief/wiki/Style-Guide#exporting-3d-models) for more information)
    * When creating 3D models, we should be basing the Scale off of the heights of the Penguin and Security Guard
        * Create _**TWO BLOCK PRIMITIVES**_ in Maya, make one the height of the _**Night Guard (150cm)**_ and the other the height of the _**Penguin (80cm)**_
        * The Penguin currently has a jump height of _**45 CENTIMETERS**_.
            * Any objects you _**WANT**_ the Penguin to be able to jump onto should be _**40 CENTIMETERS AND BELOW**_.
            * Any objects you _**DON'T WANT**_ the Penguin to be able to jump onto should be _**50 CENTIMETERS AND ABOVE**_.
    * You should _**NOT**_ need to resize objects in Unity. They should be sized correctly in Maya
        * Some resizing is fine, but if you need to make an object _**100 TIMES**_ bigger then what it is when you import it, then there's a problem with the scale or it has been imported into the Hierarchy attached to something
            * Sometimes when moving something from the Assets folder to the Hierarchy, if it is parented to something, it will take on weird size attributes. Make sure to try to import any objects into the Hierarchy by placing it in an empty space and then moving it to where to want in the Hierarchy to prevent this
    * Unity’s physics and lighting systems expect _**1 meter in the game world**_ to be _**1 unit in the imported Model file**_.
        * https://docs.unity3d.com/2019.2/Documentation/Manual/CreatingDCCAssets.html

### EXPORTING 3D MODELS:
* _**What settings to use when Exporting to Unity from Maya:**_
    * Unity can take data from Maya (_**.mb or .ma**_) using the _**FBX File Format**_
        * https://docs.unity3d.com/2019.2/Documentation/Manual/HOWTO-ImportObjectsFrom3DApps.html#Maya
    * Make sure to _**COMBINE**_ all objects in a scene before Exporting
        * Will cause issues in Unity's Hierarchy if not done
    * Make sure the objects you export are set to position _**0, 0, 0**_ and the _**PIVOT POINT**_ is in the _**CENTER-LOWEST**_ section of the model
        * Will ensure objects are easier to move around/positioned properly
    * _**Unity only supports Polygons**_, if using _**NURBS surfacers**_ or _**Patches**_, convert to _**Polygons**_
    * _**Node History can cause problems**_ sometimes with exports into Unity from Maya. 
        * In Maya, select _**Edit > Delete by Type > Non-Deformer History**_ and then re-export the model
    * _**Set visibility value on a node**_, not a shape as it cannot be animated or exported to the FBX File
    * Unity uses _**METERS**_ by default (1 Unity Unit = 1 Metric Meter), so that means by default you should set your Maya _**WORKING UNITS**_ to _**METERS**_. Here's a guide to changing your Units to meters, or exporting your FBX File with a Meter Scale.
    * _**USING METERS**_
        * Maya will Default to _**CENTIMETERS**_, so make sure you change it to _**METERS**_ when starting a new model file. Go to your Preferences (Go to _**Windows > Settings/Preferences > Preferences > Settings**_) and change your _**WORKING UNITS**_ from _**CENTIMETERS**_ to _**METERS**_. This should ensure a _**1 TO 1**_ Scale with the Unity & Maya Units.
            * ![](https://i.imgur.com/0JmjJHQ.png)
        * Once you have finished your model and are ready to export, export the file as an FBX File. Go through the FBX Export Menu and make sure your Units are set to _**AUTOMATIC**_.
            * ![](https://i.imgur.com/cbnWeHv.png)
        * If you have textures applied to the model, make sure you the _**EMBED MEDIA**_ checkbox to have the Textures/Materials be exported with the model.
            * ![](https://i.imgur.com/6U7O5fN.png)
    * _**USING CENTIMETERS (REQUIRES FBX UNIT CHANGE)**_
        * Make sure when you start up that your Preferences are set to _**CENTIMETERS**_ (Should be by Default but make sure in case) (Go to _**Windows > Settings/Preferences > Preferences > Settings**_). The Units will need to be changed in the FBX Export stage, but _**DO NOT**_ change your working Units from _**CENTIMETERS**_.
            * ![](https://i.imgur.com/0JmjJHQ.png)
        * Once you have finished your model and are ready to export, export the file as an FBX File. Go through the FBX Export Menu and make sure to turn off _**AUTOMATIC**_ and set your _**FILE UNITS**_ to _**METERS**_.
            * ![](https://i.imgur.com/t6YzHAK.png)
        * If you have textures applied to the model, make sure you the _**EMBED MEDIA**_ checkbox to have the Textures/Materials be exported with the model.
            * ![](https://i.imgur.com/6U7O5fN.png)
    * _**CHECKING UNITY SCALE**_
        * Once the model has been exported, import it into Unity and Click on the Model in the Unity Project Folder (Do this in Unity itself, not through Windows). Make sure you're in the _**MODEL**_ section of your exported model in the _**INSPECTOR**_ and check the _**CONVERT UNITS**_ (Should be '_**1m (File) to 1m (Unity)**_'). If your Model was in _**METERS**_ and was 1 in the X-Direction in Maya, it should be 1 in the X-Direction in Unity as well. If your Model was in _**CENTIMETERS**_ and was 1 in the X-Direction in Maya, it should be 0.1 in the X-Direction in Unity (As the Unity Units have converted the Maya Units into their Meter Equivelants, giving you the _**TRUE**_ Unity units of the model).
            * ![](https://i.imgur.com/SjsOgCY.png)
* _**Useful Resources:**_
    * Preparing Humanoid Assets for export
        * https://docs.unity3d.com/2019.2/Documentation/Manual/UsingHumanoidChars.html 

## Concept Art
### COLOUR GUIDELINES:
* _**What colours will be used (Primary, Complimentary, etc.):**_
    * -FILL SECTION-

### CHARACTER SCALES:
* _**What is the Height/Scale of the different characters:**_
    * Night Guard (_**150cm/1.5m**_)
    * Penguin (_**80cm/0.8m**_)

* _**What is the Height/Scale of Scene Props in comparison to the Characters:**_
    * Basic Crate (_**40cm/0.4m**_)

### CONCEPT ART EXAMPLES:
* _**What Concept Art will be available:**_
    * There should be a few examples of concept art, such as:
        * _**Scale Chart**_ (A chart showing the Scale of characters in comparison to objects in a scene. Can just be silhouettes of the objects from the front and side. Used to provide clarity when it comes to scaling)
        * _**Characters Concepts**_ (Quick Sketches of varying characters designs, mostly prototyping sketches as this stage)
        * _**Map Concepts**_ (Quick Sketches of varying map designs/layouts, mostly prototyping sketches as this stage)
        * _**UI Concepts**_ (Quick Sketches of varying UI Designs (Main Menus, On-Screen UI, etc.), mostly prototyping drawings as this stage
        * _**Final UI Designs**_ (Designs which can be imported into Unity)
        * _**Character Turnarounds**_ (Will not only help to visualise the final character designs easier but also will make the job of 3D Modellers much easier).
        * _**Prop Concepts**_ (Quick sketches of various background props (Non-interactable))
        * _**Interactable Item Sketches**_ (Quick sketches of multiple items that the player can interact within the Scene)
        * _**Usable Item Sketches**_ (Quick sketches of various usable item designs (Items the player will use to solve puzzles))
        * _**Final Usable Item Designs**_ (Can pull double duties, with final sketches/digital paintings being used for the UI and to aid in the 3D Modelling of said item)

## Texture Creation
### COLOUR GUIDELINES:
* _**What colours will be used (Primary, Complimentary, etc.):**_
    * -FILL SECTION-
* _**How will colour be used (To aid in visibility, to aid level design, etc.):**_
    * -FILL SECTION-

### WORKING ON TEXTURES:
* _**Exporting Textures:**_
    * Since how a Texture will look on a model is dependant on the Resolution of the UV Map, you should keep the Resolution of the Texture the same as the UV Map.
    * Texture Format???

### TEXTURE EXAMPLES:
* _**What Textures will be available:**_
    * For the majority of 3D Models, textures will be painted individually onto a models UV Map so there will be unique textures for most models. However, there will be some instances, either for floors, walls, and certain re-usable textures where the same texture can be re-used. These textures include:
        * -FILL SECTION-

## Animations
### MODEL EXPORT SETTINGS:
* _**What settings to use when Exporting to Unity:**_
    * If you want to use Set Driven Keys in Maya when animating, set keys on your drivers so the animation bakes properly
* _**What Framerate will Animations be made in:**_
    * Animations should be made at a constant 30 Frames Per Second.
* _**Useful Resources:**_
    * Animation from external sources
        * https://docs.unity3d.com/2019.2/Documentation/Manual/AnimationsImport.html 

## Unity
### SCENE LIGHTING:
* _**What Style of Lighting will the Scene have:**_
    * At this current stage, the game will have a Toon Lighting style similar to that of The Legend of Zelda: The Wind Waker.
* _**Useful Resources:**_
    * Toon Shader
        * https://roystan.net/articles/toon-shader.html 
### UNITY VERSION:
* _**What Version of Unity will be used:**_
    * When working on this project, _**Unity 2019.2**_ should be used to ensure compatibility among development branches

## Scripting
### Formatting:
* _**How should I format my Script Files:**_
    * At the top of the _**Script File**_, there should be a section giving the _**Name of the File**_ (Including _**Version Number**_, and _**Date of Inception**_ for that version), any _**Notes**_ needed to be seen before working on the file, a _**Description**_ of what the file does, a _**Changelog**_ and any _**Known Bugs**_.
        * ![](https://i.imgur.com/oKrDF7G.png)
    * At the bottom of the _**Script File**_, there should be a section dedicated to _**References**_. These will be links to any documentation for _**Unity/C# Functions, Variable Types, Properties,**_ etc. that are used. This will help in case people need to refer back to this information if something breaks or if someone else is unsure of how it works.
        * ![](https://i.imgur.com/7XXAZdR.png) 
    * _**COMMENT YOUR SCRIPTS!**_ Other programmers should be able to understand your code without needing to ask you, a good practice to get into is to comment each of your variables/functions so people other than you know what they do.

## Github
### Starting Up:
* _**What should I do when starting for the day:**_
    * Before you start coding, scripting, making new models or anything, jump onto _**GITHUB DESKTOP**_ and follow the following steps:
        * Open GitHub Desktop
        * Open the Directory that you will be using 
            * Penquin-Thief for the Game, PenguinThiefArt for the Art
        * On the Menu Bar at the top, select _**REPOSITORY**_, and then _**PULL**_
            * This will allow you to pull the latest files which have been updated so there is hopefully minimal conflicts
        * Once all updates have been pulled from the Origin, you are free to start working and Pushing your own work to the Origin!
            * Optionally, if you think the file you are working on is going to have people working on it back and forth, let people in the Discord know your working on that file specifically.
            * If your working in the Game Repository and want to work without there being as many conflicts, create your own scene file in the _**Penguin Thief**_ Unity Project (_**Penquin-Thief -> Unity Project -> Penguin Thief**_)

### Updating Files:
* _**If I'm making Updated versions of a file, should I make a subdirectory:**_
    * _**NO, PLEASE, DON'T MAKE MY MISTAKE!**_ There was an issue in the past in regards to this, too many files being added will blow out the size of the Repo. If you're going to update a file, update the already existing one, remember, every commit you make is a separate file system, we want to try to reduce the size as much as we can.