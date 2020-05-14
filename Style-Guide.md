# Style Guide
The Style Guide is a short guide outlining the various methods that will be used to create assets for this project. It gives a Guide as to how assets should be exported, textured, imported and so on, allowing us to refer to this Guide if we are ever stuck on what to do.

_**NOTE:**_ Some sections of this Style Guide are subject to change

## 3D Modelling
### UV MAPS:
* _**What Resolution should our UV Maps be Exported as:**_
    * This will help to dictate what the final Resolution of our game textures will be.

### 3D MODEL SCALING:
* _**What Scale should 3D Models follow:**_
    * When creating 3D models, we should be basing the Scale off of the heights of the Penguin and Security Guard
        * Until we generate those character models/establish sizes, we can work by eye and then reconfigure them once character sizes are confirmed.
    * Unity’s physics and lighting systems expect _**1 meter in the game world**_ to be _**1 unit in the imported Model file**_.
        * https://docs.unity3d.com/2019.2/Documentation/Manual/CreatingDCCAssets.html

### EXPORTING 3D MODELS:
* _**What settings to use when Exporting to Unity from Maya:**_
    * Unity can take data from Maya (_**.mb or .ma**_) using the _**FBX File Format**_
        * https://docs.unity3d.com/2019.2/Documentation/Manual/HOWTO-ImportObjectsFrom3DApps.html#Maya
    * _**Unity only supports Polygons**_, if using _**NURBS surfacers**_ or _**Patches**_, convert to _**Polygons**_
    * _**Node History can cause problems**_ sometimes with exports into Unity from Maya. 
        * In Maya, select _**Edit > Delete by Type > Non-Deformer History**_ and then re-export the model
    * _**Set visibility value on a node**_, not a shape as it cannot be animated or exported to the FBX File
    * Unity uses a _**0.01 Scale Factor**_, do not change the _**Working Units**_ in Maya from Meters. Instead when in the _**FBX Export Window**_, set export settings to _**Centimeters**_. This makes sure when models are imported to Unity; they have a Scale Factor of 1 instead of 0.01.
        * https://knowledge.autodesk.com/support/maya/getting-started/caas/CloudHelp/cloudhelp/2018/ENU/Maya-DataExchange/files/GUID-DAB74E5F-58D2-49E7-B919-BED413F44FDE-htm.html 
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