---
type: NoteCard
createdAt: 2024-12-03T08:12:24.029Z
viewedAt: 2025-12-05T13:08:16.054Z
---

# Hello MR Unity
## lab1: XR Design Space

**XR Design Space**

The goal of this unit is try out various MR apps, and to complete the options for each dimension of the XR design space, you can add dimensions if needed

*   Navigation
*   Interaction
*   Modality
*   Sensing
*   3D Processing and Rendering

**Testing students apps**

*   Aquarium, …

**Testing Unity XR interaction samples**

*   Clone :** **[**:u[GitHub - Unity-Technologies/XR-Interaction-Toolkit-Examples]**](https://github.com/Unity-Technologies/XR-Interaction-Toolkit-Examples)
*   Deploy and test the scene

**Testing Unity MR template**

*   Create an app using the default MR template
*   Deploy and test the scene

**Testing Unity collab template**

*   Create an app using the collaborative template (MR Multiplayers)
*   Deploy and test the scene

## lab2: Setting up a sample VR scene

The goal of this unit is to set up a sample VR environment and import, and animate a model inside the environment.

**Setting up a sample VR scene**

Todo: share the models with the students

[:u[https://drive.google.com/file/d/1maIKrl0GAH8nef11funqlDx_8MMH_d6i/view?usp=drive_link]](https://drive.google.com/file/d/1maIKrl0GAH8nef11funqlDx_8MMH_d6i/view?usp=drive_link)

*   Create a new project using the VR template
*   Deploy and test the scene
*   Drag and drop the Models folder inside Assets
*   Add the model Dolphin_HL_Ready to the scene
*   Adapt the Transform of the model

Notice that the materials of the model are not working fine, and change their Shader into, for example, **Universal Render Pipeline/Lit**

*   Deploy and test the scene
*   Notice that the model is not animated, it would be better if the model is animated
*   Add Animator component to the model
*   Locate the Dolphin_Controller (inside Models/Animations/Dolphin_Anim)
*   Drag and drop the Dolphin_Controller into Controller slot of Animator component
*   Deploy and test the scene

## lab3: Setting up a lever

**Setting up a lever**

![{width=605,height=auto}](attachments/Screenshot-2025-12-05-at-14.07.25-i6zi6pad11ccluyr.png)

Import this package:

**Ne pas importer** : [:u[https://drive.google.com/file/d/1o14__6NyXJ_yZSncXqwjER-VyDfEneQN/view?usp=drive_link]](https://drive.google.com/file/d/1o14__6NyXJ_yZSncXqwjER-VyDfEneQN/view?usp=drive_link)

*   Aller dans XR-Interactions-Exemples

*   Chercher “Lever”

*   Clic droit sur le prefab

*   “Export package…” 

*   Décocher “Include all scripts”

*   Enregistrer quelque part sur son pc

*   Retourner sur MR-Template

*   Dans assets, clique droit puis import package > custom package

*   Sélectionner l’export du levier précédemment fait

*   Add a GameObject Station to the scene.

*   Reset the transform of the Station GameObject

*   Add a cube to the station. The cube will be the base of the station.

*   Add **lever** prefab (pas le model) to the scene (search in assets by “lever”).

*   Make sure that the lever is well scaled and placed on the top of the base (cube).

*   Analyze the script **XR Lever**, attached to Lever, in particular, the function **onLeverActivate**.

*   Add a Particle System that releases particles when the **lever is activated**.

    *   create new empty game object
    *   rename it particules 
    *   right click on it 
    *   go to effects => particules system
    *   deactivate play on awake or it will play as soon as the project is started

*   Stops particles when the lever is deactivated, dans les paramètres du levier : 

    *   OnLeverActivate, faire glisser le particle system, mettre [ParticleSystem.play](http://ParticleSystem.play)
    *   OnLeverDeactivate, faire glisser le particle system, mettre ParticleSystem.stop

PS: “Si le levier ne marche pas, vérifier que le stickhandle est dans le slot du handle du lever”

## lab4: Setting up a new MR scene

The goal of this unit is to set up a new MR scene based on the Unity MR template, configure controllers, hands, and hand menu with passthrough.

**Setting up a new MR scene**

*   Create a new project using The Mixed Reality template

*   Create a folder Prefabs inside Assets

*   From the MR template default scene, create the following prefabs, for left/right controllers, left/right hands, their stabilizers, Turn, Move, Climb, Teleportation, Environment 

    *   Localize into the GameScene all the listed assets
    *   Open into Prefabs mode 

Hint1: drag and drop a gameObject inside the Prefabs folder to create a prefab
Hint2: you might need to use Context Menu > Prefab > Open Asset In Isolation

*   Create a new scene

*   Delete main cameraX

*   Add XR Origin (VR) rename it to XR Origin (XR Rig)

*   Add AR Session rename it XR Session

*   Update the the component Tracked Pose Driver of Main Camera gameObject using the following:

    *   Use “reference” instead of action for Position Input, Rotation Input, and Tracking State Input

*   Then, click on the donut of each slot and use XRI Head/Position, XRI Head/Rotation, XRI Head/Tracking State respectively

**Setting up controllers**

*   Add left/right controller (from the prefabs)
*   Build and test the scene

## lab5: Setting up hands

*   Add left/right hand (from the prefabs)

*   Open XR Origin and add to it the following components:

    *   Input Action Manager 
    *   XR Input Modality Manager (gère le switch entre le controller et les mains)
    *   Character Controller

*   Set up left / right controllers as well as the hands in the XR Input Modality Manager

*   Build and test the scene

## lab6: **Setting up hand menu**

![{width=497,height=auto}](attachments/Screenshot-2025-12-05-at-14.07.34-hvxl2614mkudvulj.png)

A technique that allows the user to quickly bring up a hand-attached UI. It is accessible anytime. It can be shown and hidden easily and is great for quick actions.

*   Add an empty gameObject called: XR Hand Menu
*   Make sure to reset the transform of the XR Hand Menu
*   Search for HandMenuRig among the assets and add it to XR Hand Menu
*   Inside Follow GameObject add the following SpatialPanelScroll (search for SpatialPanelScroll in the assets) set scale to 0.000375
*   Add Main Camera to the slot in the SpatialPanelScroll
*   Make sure that the Transform of XR Hand Menu and HandMenuRig are reset
*   Build and test the scene

## lab7: Setting up passthrough

*   Expand SpatialPanelScroll and locate the gameObject “Content” (it is inside “Viewport”)
*   Search for ListItemBooleanToggle in the assets and add it to the Content gameObject
*   Create an empty gameObject called “XR Environment”
*   Reset the Transform of XR Environment 
*   Search for the prefab “Environment” and add it to XR Environment
*   Add component FadeMaterial to the Environment
*   Locate “Boolean Toggle” inside ListItemBooleanToggle
*   Inside the “Toggle” component of “Boolean Toggle” locate “On Value Changed”, then, drag the Environment model under the “Runtime Only” then in the next slot, select FadeMaterial.FadeSkybox
*   Build and test the scene

“Tout ce qui est lié au player doit être dans l'arborescence de caméra offset.”

Toujours tout vérifier dans l’inspecteur et voir s' il n’y a pas des scripts dans des scripts.

The background of the passthrough will be black, to make it transparent, perform the following:

*   In the Main Camera, locate the Environment Panel in the inspector, then make the background color: solid color with: 0, 0, 0, 0 (for rbga)
*   Then add AR Camera Background and AR Camera Manager
*   Build and test the scene

## lab8: Setting up locomotion

The XR Interaction Toolkit provides a set of components for locomotion. Locomotion refers to the way users move around or navigate within a virtual environment (the XR experience).

The main components of locomotion are:

**Locomotion System**: This controls how the XR Origin (representing the user) can move or navigate in the virtual scene. It relies on XR Origin

**Continuous Dynamic Move Provider:** It lets the user smoothly move through the virtual environment over time.

**Continuous Turn Provider (replaced with Dynamic Move Provider in Unity 6)**: It allows the user to smoothly rotate over time, providing a more gradual and fluid turning motion.

**Snap Turn Provider**: It enables the user to rotate in fixed angles, providing a quick and *discrete* way to change their orientation in the virtual world.

**Grab Move Provider**: It allows the user to move in the virtual space in a way that responds to the movement of their controllers.

**Two-Hand Grab Move Provider**: This is similar to Grab Move, but it involves using both hands to not only move but also rotate and scale the user's position in response to the controller movements.

Let us configure locomotion:

*   Add an empty gameObject inside the XR Environment, call it Ground
*   Inside the Ground, add a Cube gameObject
*   Change the Transform of the Cube to make it as a ground platform
*   If you wanted change the color of the ground by creating a material
*   Add an empty gameObject called XR Locomotion
*   Reset Transform of the XR Locomotion
*   Add the component Locomotion Mediator to the XR Locomotion
*   Add the component XR Body Transformer to the XR Locomotion
*   Inside XR Locomotion, add the prefabs, Turn and Move
*   Build and test the scene

## lab9: Setting up teleportation

The XR Interaction Toolkit provides a set of components for teleportation. Teleportation is a way of navigation where the user jumps from one place to another in the virtual world.

There are two main components to enable teleportation:

**Teleportation Provider**: Allows the user to move instantly from one place to another within the XR environment as if they are teleporting. It relies on the **Locomotion System**.

**Teleportation Area**: This is an interactable. It enables teleportation for a GameObject.

Let us configure teleportation:

*   Add Teleportation prefab to the XR Locomotion
*   Add the component Teleportation Provider to the Teleportation gameObject
*   Inspect Teleportation and drag and drop the component XR Locomotion into the slot Mediator
*   Add component teleportation area to the ground cube and set interaction layer mask to teleport
*   Build and test the scene

## lab10: Setting up grab interaction

Let us set up the grab interaction to the dolphin gameObject:

*   Add the dolphin to the scene if is not already in the scene
*   Attach the Rigidbody component to dolphin gameObject
*   Attach the BoxCollider component to dolphin gameObject
*   Adjust the BoxCollider around the dolphin gameObject
*   Attach the XR Grab Interactable component to dolphin gameObject 
*   Build and test the scene

## lab11: Setting up affordances

Affordance is the type of feedback the user receives when interacting with objects in the scene. This could be color or audio (There is also an automatic haptic in Meta Quest).

Let us add two affordances: color and audio to the dolphin

*   Add a gameObject to the dolphin gameObject, call it “Interaction Affordance”
*   Attach the script component “XR Interactable Affordance State Provider” to the Interaction Affordance
*   Uncheck Ignore Focus Events in the script properties
*   Add a gameObject to the Interaction Affordance gameObject, call it “Color Affordance”
*   Add a grameObject to the Interaction Affordance gameObject, call it “Audio Affordance”
*   Attach Color Material Property Affordance Receiver to the Color Affordance (This will automatically add Material Property Block Helper component)
*   Inspect Color Affordance, and drag and drop the Dolphin_Body into the slot ‘Renderer’ of Material Property Block Helper
*   Inspect Color Affordance, and drag and drop the Interaction Affordance gameObject into the slot of ‘Affordance State Provider’ of Color Material Property Affordance Receiver
*   Click on the donut of Affordance Theme Datum of Color Material Property Affordance Receiver and search for ColorAffordanceTheme
*   Inspect Color Affordance and check the box labeled **Replace Idle State Value With Initial Value** to ensure the original color of the material is used when the state returns to idle.
*   Attach Audio Affordance Receiver to the Audio Affordance gameObject
*   Drag and drop the Interaction Affordance gameObject into the slot of ‘Affordance State Provider’ of Audio Affordance Receiver
*   Click on the donut of Affordance Theme Datum of Audio Affordance Receiver and search for AudioAffordanceTheme
*   Build and test the scene

Learn more:

*   [:u[https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/affordance-system.html]](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/affordance-system.html)

## lab11: Setting up a wheel

*   Do the same as in Unit 3 to add the wheel prefab
*   Analyze the script **XRKnob** attached to the wheel prefab
*   In particular, the function **onValueChange**.

## lab12: Setting up a climb

*   Create a gameObject called Climb

*   Search for the prefab Ladder and add it to the Climb gameObject

*   Import the asset Climbing Wall using the link below

    *   [:u[https://drive.google.com/file/d/1PH9V-VD41P6b_nOZTfzXrU8XFUTnHfVC/view?usp=drive_link]](https://drive.google.com/file/d/1PH9V-VD41P6b_nOZTfzXrU8XFUTnHfVC/view?usp=drive_link)

*   Search for the prefab Climbing Wall among the assets and add it under the Climb gameObject

*   Notice that the handles of the ladder have Climb Interatable component

*   Notice that the routes of the wall have Climb Interatable component

*   Add Climb prefab to the XR Locomotion

Todo

[:u[https://docs.google.com/document/d/1mtyJnhl_9htLskLBJkOG2q796429YDnedtuKBWI_PLk/edit?usp=sharing]](https://docs.google.com/document/d/1mtyJnhl_9htLskLBJkOG2q796429YDnedtuKBWI_PLk/edit?usp=sharing)
