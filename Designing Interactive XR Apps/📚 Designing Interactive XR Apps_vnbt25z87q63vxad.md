---
{}
---

# 📚 Designing Interactive XR Apps

---

# XR Unity - Course Introduction

![{width=413,height=auto}](attachments/Immersive-digital-learning.png)— source: <https://laval-virtual.com/>

XR or Extended Reality, is an emerging technology to create immersive applications and experiences that blend digital and real-worlds. It spans Augmented Reality (AR), Virtual Reality (VR), and Mixed Reality (MR), which we will learn more about in this course.

We designed this course around labs and projects to help you understand and practice the main concepts. We will be using **Unity**.

We will explore the spectrum of 3D and XR, including AR, VR, and MR. Along the way, we will tackle the most important concepts of Unity, such as scene, camera, rendering, gameObject, c# programming, scripting, effects, and many more.

## What is Unity?

Unity is a real-time graphics authoring tool by Unity Technologies. It is an IDE for real-time graphics. Developers can use Unity to create different types of applications, including 2D, 3D, and XR. Unity has interesting features:

- Cross-platform: Using Unity, developers can use more or less the same tools to create and package applications for different devices, Android devices, iOS, headsets, windows, and even the web using WebGL.

- Structured editor programming: Using Unity developers can program a wide range of aspects of their applications using simple structured editing, drag-and-drop, drop-down menus, and configuration templates.

- Visual programming: Unity offers possibilities for developers and graphics creators to create and manipulate, 3D objects, behaviors, and interactions using a visual interface, very much like “Scratch.”

- Scripting: In addition to structured editor, and visual programming, Unity offers a programming approach called scripting, using C# (.NET C-Sharp, but also other languages) to create more advanced features.

  Unit is a real-time graphics tool developed by Unity Technologies. It's an integrated development environment (IDE) used for creating 2D, 3D, and XR applications. Key features include

## Why Unity?

XR relies on a wide range of computer graphics technologies, including 3D rendering, physics simulations, camera processing, computer vision, such as object and body tracking, and many more. Such technologies can be hard to work with and master. Luckily, **Unity** has many built-in tools that make the process of creating XR applications easier for developers.

# XR Affordance

XR affordance is the technique used to create visual and auditory feedback to interaction states. Objects in 3D scene can have different states, such as hovered, selected, and activated.

# XR Comfort

In the context of XR, "comfort" often refers to creating an immersive and enjoyable experience for users while _minimizing discomfort_ and negative side effects. Here are some aspects related to XR comfort:

1.  **Motion Sickness:** Many XR experiences involve simulated movement, which can lead to motion sickness in some users. Designing experiences with smooth motion, reducing latency, and providing reference points can help mitigate motion sickness.
2.  **Visual Comfort:** Some visual design can lead to eye strain and fatigue. Factors such as screen resolution, field of view, and display refresh rate contribute to visual comfort.
3.  **Interaction Design:** User interfaces and interaction methods should be intuitive and user-friendly to enhance the overall comfort of the XR experience. Intuitive controls, accurate tracking, and responsive interactions contribute to a positive user experience.

# XR Applications Types

There are a wide range of applications for XR. Here is a small list:

## Immersive Virtual Experiences

- Users are fully immersed in a virtual environment, replacing their real-world surroundings.
- VR headsets block out the external environment, creating a sense of presence in the virtual world.
- Ideal for experiences seeking to place users in an isolated and immersive virtual world.

## Augmenting Real-world With Digital Content

- Digital content is overlaid on the user's real-world view (or field of view) to inform, educate, or entertain the user.
- AR is often accessible and can be experienced through mobile devices, smart glasses, or AR headsets.
- Enhances real-world experiences by providing additional information or interactive elements.

## Blending Virtual and Real Worlds

- Blends virtual and real-world elements, allowing digital content to interact with the user's environment.
- Users maintain awareness of the physical space while engaging with virtual objects.
- Offers a balance between immersion and real-world awareness.
- Ideal for experiences seeking to incorporate elements of both VR and AR.

## Training, Simulations, and Skill Development

- XR is used to simulate real-world scenarios for training and skill development.
- Users can practice and refine skills in a risk-free virtual environment.
- Provide access to
- Provides hands-on training in a safe and controlled environment.
- Ideal for users seeking practical, experiential learning.

## Immersive Collaboration

- Enables users in different locations to collaborate in a shared virtual space.
- Real-time communication and interaction with digital content enhance collaboration.
- Facilitates remote teamwork and meetings with a sense of presence.
- Appeals to users looking for effective collaboration tools in a virtual setting.

## Education and Learning

- XR transforms traditional educational content into immersive and interactive experiences.
- Users can explore 3D models, go on virtual field trips, and engage with educational content in novel ways.
- Enhances learning experiences by making them more engaging and memorable.
- Appeals to users seeking innovative educational tools.

## Entertainment and Gaming

- Immersive gaming experiences in VR, interactive storytelling, and virtual concerts.
- Users engage with digital content in new and exciting ways.
- Provides entertainment that goes beyond traditional mediums.
- Attracts users looking for novel and immersive entertainment experiences.

# XR Coordinate System

![{width=692,height=auto}](attachments/a465e4c5-b6ca-4006-a40e-1aa9ad2ebc5d.png)— source: [oreilly.com](https://www.oreilly.com/library/view/learn-arcore/9781788830409/03e5338d-02f1-4461-a57a-ef46a976f96b.xhtml)

XR toolkits place virtual objects in the real world so that they look like real objects. To do so, toolkits, rely on **spatial coordinate systems**.

All objects we add to an XR scene have XYZ coordinates. These are cartesian coordinate systems, which can be right-handed or left-handed (Unity is left-handed).

# XR Spatial Mapping

![{width=281,height=auto}](attachments/spatialmapping_image.jpg)— source: <https://docs.unity3d.com/2019.2/Documentation/Manual/SpatialMapping.html>

Spatial mapping involves using sensors, cameras, or other technologies to capture the geometry, structures, surfaces, furniture, doors, features, and layout of a physical space. XR applications that require spatial mapping apply room scanning to collect to create a digital representation of the environment.

# XR Taxonomy

Taxonomy of Extended Reality Applications:

1.  **Spatial Exploration:**

    - _Overview+Detail:_ Enabling users to have an overview of a spatial environment while allowing them to explore specific details.

2.  **Training and Simulation:**

    - _Skill Development:_ Providing immersive experiences for users to acquire and enhance specific skills in a safe and controlled virtual environment.

3.  **Healthcare and Therapy:**

    - _Rehabilitation:_ Using XR for physical or cognitive rehabilitation exercises and therapeutic interventions.

4.  **Education:**

    - _Immersive Learning:_ Creating interactive and immersive educational experiences for subjects ranging from history to science.

5.  **Collaborative Workspaces:**

    - _Virtual Meetings:_ Facilitating remote collaboration through virtual meeting spaces that go beyond traditional video conferencing.

6.  **Entertainment:**

    - _Immersive Gaming:_ Offering interactive and immersive gaming experiences that leverage virtual and augmented reality technologies.

7.  **Architecture and Design:**

    - _Virtual Prototyping:_ Allowing architects and designers to visualize and interact with 3D models of buildings or products before physical creation.

8.  **Marketing and Advertising:**

    - _Virtual Product Showcase:_ Providing customers with immersive experiences to explore and interact with products before making a purchase decision.

9.  **Cultural Heritage and Tourism:**

    - _Virtual Tours:_ Offering virtual tours of historical sites, museums, or tourist destinations to enhance the cultural and tourism experience.

10. **Real Estate:**

    - _Virtual Property Tours:_ Enabling potential buyers or tenants to virtually explore properties, including interior spaces.

11. **Manufacturing and Maintenance:**

    - _Assembly and Maintenance Training:_ Using XR to train personnel on assembly processes and maintenance procedures for complex machinery.

12. **Social Interaction:**

    - _Virtual Hangouts:_ Creating social spaces in XR where users can interact with others through avatars and engage in various activities.

13. **Emergency Response and Military:**

    - _Simulated Scenarios:_ Providing realistic simulations for emergency responders and military personnel to practice decision-making and crisis management.

14. **Accessibility Solutions:**

    - _Assistive Technologies:_ Developing XR applications to enhance accessibility for individuals with disabilities, aiding in communication or daily tasks.

15. **Data Visualization:**

    - _Interactive Data Exploration:_ Transforming complex datasets into immersive visualizations, allowing users to explore and analyze information spatially.

16. **Sports and Fitness:**

    - _Virtual Training:_ Offering virtual coaching sessions and training simulations for athletes and fitness enthusiasts.

17. **Retail:**

    - _Virtual Shopping:_ Creating virtual storefronts where users can browse and purchase products in a simulated retail environment.

18. **Environmental Awareness:**

    - _Virtual Field Trips:_ Taking users on virtual journeys to natural environments to promote environmental awareness and education.

19. **Remote Assistance:**

    - _Augmented Support:_ Using augmented reality for remote assistance, allowing experts to guide and troubleshoot real-world issues in a virtual overlay.

20. **Immersive Art and Creativity:**

    - _Virtual Art Galleries:_ Showcasing and experiencing art in virtual spaces, allowing for creative expression beyond traditional mediums.

This taxonomy aims to categorize the diverse applications of extended reality across various domains. Each category addresses specific use cases and functionalities within the broader spectrum of XR applications.

# XR Other Advanced Concepts

# XR Locomotion

XR locomotion is the technique used to enable movement around in XR environments. It allows users to navigate and explore virtual worlds.

It has two components:

1.  **Translation:** User’s movement within the virtual environment. This can include walking, running, or using other means to change the user's position
2.  **Orientation:** User's orientation or direction. This can involve turning, rotating, or changing the user's viewpoint to explore the virtual space

For the orientation we can distinguish between **snap turning or continuous turning**.

# XR Navigation and Affordances

# XR Rays

Ray is an XR technique that draws a ray out from the center of the user's palm or controller. Rays are extensions of users’ hands.

# XR Devices

**Objectives**

- Understand and identify devices by type
- Understand and explain the characteristics of each type of XR devices
- Summarize the differences between tethered vs. untethered devices

## Head-worn

![{width=403,height=auto}](attachments/NextWaveSTEM.jpg)

Also called Head-Mounted Displays (HMDs), are designed to be worn on your head like a pair of glasses or goggles. They provide an immersive experience by blocking out the outside world and displaying digital content directly in front of your eyes. Examples of HMDs include Oculus Rift, HTC Vive, Meta Quest, and PlayStation VR.

## Hand-held

![{width=443,height=auto}](attachments/hand-held.png)— source: [oreilly.com](http://oreilly.com)

Are held in hand and use a screen that is positioned in field of view of the user. Smartphone or tablet, are great examples of hand-held devices. Modern hand-held devices are equiped with capabilities, sensors, and cameras to enable 3D rendering, real-time tracking, GPS, depth, etc.

## Smart-glasses

![{width=455,height=auto}](attachments/magic-leap.jpeg)— source : [magicleap.com](http://magicleap.com)

Smart glasses are wearable devices that display information overlaid onto the real world. They typically have a see-through (or pass-through) display and may also include features such as voice assistants, fitness tracking, and augmented reality capabilities. Examples of smart glasses include Google Glass (discontinued), Ray-Ban Meta Smart Glasses, Ray-Ban Stories, Magicleap 2, etc.

## Tethered and untethered devices

Tethered devices require a connection to a computer or other device to function, while untethered devices do not. Tethered devices often offer higher performance and more advanced features, but they can be limited by the constraints of their connection. Untethered devices, on the other hand, offer greater mobility and convenience, but may sacrifice some performance and features compared to tethered devices.

For example, a tethered VR headset like the first Apple Vision Pro requires a powerful computer to run and provides high-quality graphics and motion tracking. On the other hand, an untethered VR headset like the Meta Quest 2 offers a simpler and more affordable option.

## Choosing a type of reality

XR experiences are created differently. Here is a small list of recommendations to keep in mind when choosing a type of reality.

### Level of immersion AR/VR/MR:

- Fully immersive with no real word, require a headset
- A mix of both real and virtual worlds MR (AR/VR)

### Indoors/outdoor experiences

- Location can be restricted, especially indoors (GPS)
- Tethered devices are not suitable for outdoors
- The intensity of the sun can impact experiences
- Same for the dark environment can impact experiences

### Graphics rendering

- Might require powerful resources of devices (e.g., hand-held)

# XR Environment

![{width=281,height=auto}](attachments/xr-env.png)

;jhkjh jh jkh

— source: Unity XR Interaction Toolkit

XR environment refers AR or VR environment in which the XR application takes place. In Unity often the environment includes environmental features, such as terrains, landforms, vegetation, sky, and light.

The XR environment is important for providing immersive experiences, where users can interact with digital and real objects, and get real-time feedback (haptic, auditory, visual).

## haezzd

| azraz |     |     |
| ----- | --- | --- |
| azrza |     |     |
| zar   |     |     |

# azzr

aramlzrkza

azr

azr

- a
- azr
- az

# XR Light Estimation

![{width=281,height=auto}](attachments/1_gsk2xJWU5G2T6kCp7CSPMw.jpg)— source: <https://medium.com/samsung-internet-dev/integrating-augmented-reality-objects-into-the-real-world-with-light-and-shadows-12123e7b1151>

In XR (AR/MR) the user environment has already a real light. Light estimation is a technique for capturing, replicating, and integrating the user environment's light in XR.

As the user moves through their environment, their device will take pictures and build an internal representation of the lighting, which is then injected into Unity's lighting system for use with materials and shaders.

# XR UX

## Design process

## Prototyping an XR experience

## Bodystorming

## Acting

## Storyboarding

## Spatial awareness

# XR Teleportation

Is the technique users instantly move to another location in XR, just by pointing to a location and commiting with a gesture or button press.

# XR Scene Understanding

![{width=281,height=auto}](attachments/su-shapequery-300px.jpg)

— source: [learn.microsoft.com/en-us/windows/mixed-realit](http://learn.microsoft.com/en-us/windows/mixed-realit)

XR scene understanding combines spatial mapping and computer vision techniques to process and understand details in the environment. The user’s devices (e.g., XR) receive raw data from the sensors (e.g., camera). The received information is unstructured. For example, the devices can receive portions of the walls of over a period of time, which might not be understood as walls. With scene understanding, we can process raw information and create more higher-level representations, such as walls, floor, ceilling, etc. This enables users to interact intelligently with the real world objects.

# XR Spatial Anchors

A spatial anchor is a point in the physical world that is mapped and tracked in both the real world and the virtual world.

Anchors are important to place virtual content in specific locations in the physical environment. This ensures that when users move their devices or change positions, the virtual content stays in place in the real world.

# XR prototyping

Learn more about prototyping

<https://learn.microsoft.com/en-gb/windows/mixed-reality/discover/case-study-expanding-the-design-process-for-mixed-reality>

# Introduction to XR

**Objectives**

- Define AR, VR, XR

- Explain the difference between

  - marker-based XR
  - marker-less XR
  - gps-based XR
  - plane-based XR
  - head-worn XR
  - hand-held XR

- Identify practical uses cases for AR and VR

## What is XR?

XR is an emerging technology (aka. spatial computing) that:

- Blends physical and digital worlds
- Create multimodal, spatial, and immersive experiences and applications

XR is multimodal because it blends visual, haptic, auditory interactions that are realistic, as far as possible.

XR is also spatial because most interactions are anchored in physical and/or virtual spaces and environments.

And finally, XR is immersive because it create realistic and believable worlds that blur boundaries between the real and the digital world.

As an emerging technology, XR has it’s own toolsets that is worth learning and mastering.

## XR is spectrum of three realities

XR is an umbrella term that includes three types of realities: **_augmented reality_** (AR), **_virutal reality_** (VR), and **_mixed reality_** (MR). We often get asked what’s the difference between theses three realities. There is a subtle difference between these technologies. However, the field of XR is still developping and boundaries are a bit blured.

In the following sections, we will define in a bit more detail, each type of reality. But here are some condensed definitions:

- AR: Layers virtual content over a user’s real environment
- VR: Simulates a self-contained virtual environnment around the user
- MR: Blends virtual and user’s real environment with interaction between both

## XR interaction

XR is charachterized as human-computer-environment interaction.

- Human understanding: capturing human interactions and input, inclusing, position, hand-tracking, eye-tracking, and speech

<!---->

- Environment understanding: mapping and anchoring of spaces, surfaces, locations, and objects
- Computer processing: sensing, rendering and keeping track of both human and environment

## XR Architecture

![{width=538,height=auto}](attachments/Screenshot-2023-11-17-at-16.29.18.png)

## **XR provider plugins (plugin framework)**

**XR Plug-in Management plugin in unity editor** is the main entry points.

They provide basics for XR dev in unity, in particular, abstractions to design cross platforms applications

## Developer tools (aka. support packages)

Package build on XR plugin framework to add application-level features and developers tools

# AR

AR involves a new set of design challenges compared to VR or 3D applications. AR aims to overlay virtual content over real world environment around a user. To do so, we should dertermine what and when to places virtual objects depending on the information received from users’ device (camera) and update the scene accordingly, in real time. This typically includes, detecting objects in a scene, such as vertical planes, like walls, floors, horizontal surfaces like tables, as well as locations, people, faces, among others. AR application process such information in realtime to create a user experience.

## AR Scenes

Most objec of AR scene are not 3D objects rather GameObject added at runtime and created as prefabs.

# XR Unity Export and Import Assets

When working on a Unity project, often we need to work with assets in two ways:

1.  **Sharing assets**, such as prefabs, materials, scripts, or scenes, with others, or
2.  **Finding assets**, such as prefabs, materials, scripts, or scenes, in other projects, and importing them into our project for reuse

To do this, we can export these assets as a package or assets that we import into other Unity projects

## **Exporting assets**

To export assets in Unity, follow these steps:

1.  Select the asset(s) you want to export. You can select individual assets or multiple assets by holding down the shift key while clicking on them.
2.  Go to File > Export Package.
3.  Choose the file format you want to save the package in. Common formats include .unitypackage
4.  Name your package and choose a location to save it.
5.  Click "Export" to save the package.

## **Importing assets**

Importing assets into Unity is the opposite process of exporting them. When someone sends you a package containing assets, you can import them into your Unity project by following these steps:

1.  Open the Unity editor and go to Assets > Import …
2.  Follow the steps

# Unity Scene

In Unity 3D applications, represents **GameObjects** in a three-dimensional space. In XR applications, the scene also includes real objects in the environment, such as floor, ceiling, wall, etc.

In Unity, a scene is an object that we create inside a project and add the Hierarchy. Scene objects have the Unity logo icon.

A scene is the main entry point of an application. When we deploy a Unity application, we deploy a scene that includes all the GameObjects of the application.

![{width=281,height=auto}](attachments/Screenshot-2023-12-16-at-08.02.03.png)

# Unity Rigidbodies

Rigidbodies are types of components in Unity. They are an essential part of the physics interactions with GameObjects. They represent the physical properties of an object, such as mass, drag, and bounciness. Without a Rigidbody, an object won't react to physics forces, such as gravity, collisions, and others.

![{width=281,height=auto}](attachments/rigidbody.png)— Rigidbody

You can learn more about Rigidbody here <https://docs.unity3d.com/Manual/class-Rigidbody.html>.

# Project - Unity 3D - VR — Gallery

# Unity Input System

![{width=281,height=auto}](attachments/input-system.jpg)— source: [Unity Blog](https://blog.unity.com/engine-platform/introducing-the-new-input-system)

Unity Input System is a package that allows users to interact with XR applications using a

- device (such as a keyboard)
- touch screens (such as on a mobile)
- gestures (such as hand interaction on Meta Quest 3)

Input System can be configured using scripts or editor. We create actions and assign to them inputs, such as the left or right mouse button, etc.

![{width=281,height=auto}](attachments/input-system-2.png)— Input system editor

Unity supports a wide range of inputs

- Keyboards and mice
- Joysticks
- Controllers
- Touch screens
- Movement-sensing capabilities of mobile devices, such as accelerometers or gyroscopes

# Unity Basic Concepts

# Unity Hub

Unity Hub is a desktop application that manages module **installs** and **projects** for Unity.

The **installs** panel enables the installation of a Unity version and the modules needed, such as build modules, Android, Windows, iOS, etc.

The **projects** panel manages projects, such as adding existing or creating new projects.

![{width=288,height=auto}](attachments/unity-hub.png)— Unity Hub

Unity requires a user license. There are free plans, such as students and communities.

Unity Hub comes with different tempates for different types of projects

![{width=281,height=auto}](attachments/unity-hub-templates.png)— Unity Hub tempaltes

# Unity GameObject

**GameObject** represents any object that can exist in a Scene. For example, in 3D a scene, sky, terrain, and buildings, buttons, are GameObjects. Generally, everything we add to a scene in the Hierarchy window is a GameObject.

![{width=261,height=auto}](attachments/inspector.png)— GameObjects in the Hierarchy window

In addition, there is the GameObject class API which provides methods to work with the GameObject in Unity scripting code.

GameObject API methods include:

- Finding GameObjects
- Making connections and sending messages between GameObjects
- Adding and removing components attached to GameObjects
- Setting values to GameObjects’ status, position, rotation, scale, etc.

# C# Language Basics

# Unity Editor

The user interface of Unity editor is composed of five main elements: **windows**, **dialog windows,** **menus**, **canvas**, and **structured editors**.

Some of the editor windows are coordinated. We often refer to this as “coordinated views.” When some windows are coordinated, and a user interacts with one window, the other windows get changed or updated depending on the the user interacts with. In Unity, the Hierarchy, Inspector, and Project windows are coordinated. For example, the Inspector, as its name suggests, enables inspecting GameObjects. When we select a GameObject the Inspector shows the components of the selected GameObject.

## Main Windows

The main windows of the editor are **Project**, **Hierarchy**, **Inspector**, **Console**, **Scene**, and **Game**. Each window enables users to perform various tasks, such as creating and manipulating GameObjects, scripts, components, and other tasks. The below image highlights the main windows. The windows are arrangeable. We can drag-and-drop windows to change the layout of the editors.

![{width=623,height=auto}](attachments/unity-editor.png)— Figure: Project Settings

## Dialog Windows

Dialog windows are secondary windows that allow the user to perform quick actions while maintaining the context of their primary task. For example, a user might be editing a GameObject for a scene, and then open a dialog window to download and install a package. Once the package is installed, the user resumes editing the GameObject. There are different dialog windows in Unity. Below, we highlight the most important ones.

## Main Menus

In addition to the windows, the Unity editor has menus. There are two types of menus: the **top menubar** and **contextual menus**. The top menubar is located on the top of Unity editor. It enables access to all functionalities of Unity.

Contextual menus are menus that we can open using a right-click on different windows. We call them contextual menus because each window offers different options in the menu. Depending on the context (meaning, the right-clicked window) the menu differs.

In particular, three menus are used quite used in the top manubar.

### Menu: File > Build Settings

This menu opens a dialog window listing different platforms for the project. The available platforms are the ones already installed using the Unity Hub. The main actions in this dialog window are:

[[/notes/Unity Hub]]

- Add Scenes: To add/remove scenes that we want to package in the build.
- Switch Platform: To change the build for the target platform, for example from Windows to Android.
- Run Device: To select a device we want to deploy the build on, for example, a smartphone or a headset.
- Player Settings: To configure various settings of how Unity builds and renders the application.

![{width=428,height=auto}](attachments/build-settings.png)— Figure: Build Settings

### Menu: Edit > Project Settings

The project settings diago enable us to configure various (see image below). It has three main parts:

**A.** Settings Panels: settings are organized by category, that can be selected from the panels.

**B.** Setting detail: options of a setting category.

**C.** Search field: can help find a setting option by keywords or labels. Options that correspond to a keyword are highlighted in the setting detail.

![{width=431,height=auto}](attachments/project-settings.png)— Figure: Project Settings

### Menu: Window > Package Manager

The package manager is a dialog window that allows us to manage packages in a project, including, viewing, installing, and removing packages. Packages can be any type of assets, such as prefabs, materials, shaders, and scripts, that we can install and use in our projects.

Package Manager has different parts.

**A.** List of packages in the project

**B.** Menu for installing a package

**C.** Menu to explore and find packages

**D.** Unique name of a package. We can also install packages by their names

**E.** Some packages come with samples that we can install as well

![{width=392,height=auto}](attachments/package-manager.png)— Figure: Package manager

# Unity Component

Components are the building blocks of Unity. In Unity, we often say that GameObjects are “containers” of components. In other words, to create GameObjects with unique behaviors, such as the possibility to detect a surface or a plane, we add specific components to the GameObject. In the image below, a GameObject is selected in the Hierarchy Window. The inspector shows all the components attached to the GameObject. The components are stacked vertically.

![{width=235,height=auto}](attachments/inspector.png)— Inspector window

## Attaching components to GameObjects

As we will explore later, Unity has three ways of attaching (adding) components to GameObjects:

- Using the Inspector Window by clicking on the button “Add Component” (see X in the image)
- Using drag-and-drop, such as dragging a Unity script file and dropping it on GameObject’s Inspector window
- Or using, scripting to attach a component in a Unity script code

# Unity Colliders

Colliders are types of components in Unity. They are an essential part of the physics simulation of GameObjects. Colliders detect collisions between GameObjects. In Unity, colliders offer APIs to respond to collisions between GameObjects, when they are detected.

There are several types of colliders in Unity, with different behaviors.

The most common types of colliders are:

**Box Collider**: A 3D rectangular shape that surrounds an object. It's commonly used objects, such as walls, floors, and ceilings.

**Sphere Collider**: A sphere that surrounds an object. It's commonly used for objects, such as balls, characters, and projectiles.

**Capsule Collider**: A cylindrical shape with hemispherical ends. It's commonly used for character controllers, such as player avatars or NPCs.

We can add colliders to objects as components. Below is an example of a mesh collider.

![{width=630,height=auto}](attachments/mesh-colliders.png)— Mesh Collider

# Unity Camera

A component that creates an image of a particular viewpoint in your scene.

It is the player's view of a scene (player's eyes). Unity supports both perspective (realistic) and orthographic (fixed size) cameras.

Unity has a camera component that handles the logic of the camera. The camera component offers various options. In a project, usually, we will have (or create a new) GameObject and attach to it the camera component.

![{width=281,height=auto}](attachments/camera.png)— Unity camera component

# Unity Particle Systems

The Unity Particle System is a powerful tool to create simulations of moving effects. This includes moving fluids, liquids, clouds, smoke, flames, magnetic fields, etc.

## Add Particle Systems to your scene

The simple way to add a Particle System to a scene is to

- Right-click on the Hierarchy

<!---->

- Select GameObject > Effects > Particle System

To add a Particle System to an existing GameObject

- Select the GameObject and click on “Add Component”
- Search and select Particle System

## Want to learn more

You can learn more about Unity Particle System in this module: <https://learn.unity.com/tutorial/introduction-to-particle-systems>

# lab - Getting started with Unity editor

## Overview

In this lab, you will learn the most important concepts of Unity editor by creating a real-world Gallery project. Interestingly, you will be able to build and deploy the Gallery in both 3D and VR environments.

## **Objectifs**

- Comprendre et savoir démarrer Unity
- Travailler avec unity et comprendre la structure d'un projet unity
- Être capable de manipuler la caméra, les scenes, les assets, les prefabs, les materials(et de réutiliser les scripts)
- Être capable de builder et de déployer un projet Unity pour différentes plateformes (Meta Quest - VR)

## **Lessons**

- Get started with unity
- Unity hub
- Unity editor
- Project setup
- Scene objects
- Assets
- Prefabs
- Materials
- Scripts
- Animations
- Build and deploy projects, Meta Quest
- Git for unity project

## **1- Get started with Unity**

**Définition** :

Unity est une **plateforme de développement de jeux vidéo** en 3D et 2D

multiplateforme développée par Unity Technologies. Elle permet de créer

des jeux, des applications et des expériences en temps réel pour

diverses industries et plateformes. Unity propose des fonctionnalités

intégrées, une boutique d'assets et un éditeur visuel pour faciliter la

création de jeux.

L'idée de Unity est de pouvoir déployer des applications pour

différentes plateformes à partir d'une plateforme de développement

unique.

## **2- Unity Hub**

Le unity Hub est un portail qui permet de

- gérer vos licences unity,

- télécharger différentes versions de Unity

- créer un nouveau projet

- accéder à vos projets

- accéder à des tutoriels

- accéder à des forums, blog etc ...

![](:u[media/image9.png]){width="4.921875546806649in"

height="3.7801531058617672in"}

Le Unity Hub est déjà installé sur vos postes. Vous pouvez l'ouvrir pour

voir à quoi il ressemble, quelle est la version installée ?

...........................................................................................................................

Pour lancer Unity depuis le Unity Hub, vous pouvez créer un nouveau

projet ou ouvrir un projet existant.

Si plusieurs versions de Unity sont installées sur votre poste, vous

devez choisir la version avec laquelle vous voulez travailler.

**Démonstration**

Création d'un nouveau projet

**C'est à vous :**

1. Dans le unity hub, cliquez sur "new project"

2. Sélectionnez le template 3D CORE

3. donnez un nom à votre projet

4. cliquez sur "create project"

![](:u[media/image13.png]){width="6.267716535433071in" height="5.125in"}

## **3- Unity editor**

L'interface de développement de Unity est composé de:

- en haut

menu principal

- sur la gauche: le détail de la scène actuellement ouverte

- sur la droite: l'inspecteur qui affiche le détails de l'objet

sélectionné

- au centre : la fenêtre d'affichage de la scène, et l'affichage du

jeu en cours de fonctionnement.

- en bas : l'accès aux différents fichiers du projet et à la console.

![](:u[media/image15.png]){width="6.267716535433071in"

height="3.361111111111111in"}

### **2a- les scènes**

![](:u[media/image4.png]){width="5.677083333333333in" height="7.03125in"}

### **2b- l'inspector**

L'inspecteur affiche l'ensemble des informations et des composants

concernant un objet sélectionné dans la scene.

Il permet aussi d'ajouter des components et des scripts à l'objet

sélectionné.

![](:u[media/image8.png]){width="4.822916666666667in"

height="7.760416666666667in"}

Ci-dessus, le détail de l'objet camera est affiché dans l'inspector.

### **2c- fenêtre de visualisation**

#### **visualisation de scène**

La fenêtre de visualisation permet de visualiser l'ensemble de la scène.

On peut y sélectionner un ou plusieurs objets, modifier leurs positions,

ajouter ou supprimer de nouveaux objets.

![](:u[media/image5.png]){width="5.484375546806649in"

height="3.3811931321084865in"}

#### **visualisation de Game**

L'onglet game de la fenêtre de visualisation permet d'afficher le jeu

en temps réel. On y voit le point de vue de la caméra.

![](:u[media/image3.png]){width="5.463542213473316in"

height="3.3761417322834646in"}

## **4- Project setup**

Un projet unity doit être organisé pour ne pas s'y perdre et éviter les

erreurs.

A la racine de votre projet unity vous avez un dossier assets. Ce

dossier doit être proprement organisé.

![](:u[media/image11.png]){width="5.8125in" height="4.645833333333333in"}

Une proposition d'organisation peut être celle présentée ci-dessus. Les

notions de prefabs de matériels et de scripts vous sont peut être

inconnues, nous reviendrons sur chacune de ces notions plus tard dans

les prochains TP.

## **5- Scène**

**Définition** : une scène peut être définie comme un conteneur

d'assets. Elle contient tout ou partie d'un jeu ou d'une application.

Elle peut contenir des environnements, des personnages , des obstacles

et des interfaces utilisateurs.

Un projet peut contenir autant de scènes que vous le souhaitez.

A la création d'une nouvelle scène, les éléments de base y sont disposés

par défaut : une caméra et une source de lumière.

![](:u[media/image2.png]){width="3.330787401574803in"

height="4.088542213473316in"}

Le nombre de scènes dépendra de l'organisation, de l'architecture de

votre projet.

L'API unity comprend une définition de l'objet Scene. Cet objet permet

entre autres d'accéder à des informations sur la scène : name, path,

isLoaded, GetRootGameObjects...

Plus d'informations sur l'objet Scene dans la doc de Unity :

[[Unity - Scripting API: Scene

([unity3d.com](http://unity3d.com))]{.underline}](<https://docs.unity3d.com/ScriptReference/SceneManagement.Scene.html>)

## **6- Assets**

**Définition**: Dans Unity, un asset est un élément de contenu qui peut

être utilisé dans un projet, tel que des modèles 3D, des textures, des

sons, des scripts, des animations, des matériaux, des scènes, des

Prefabs, etc...

Les assets sont des fichiers qui peuvent être importés, créés, modifiés

et exportés dans Unity.

Ils sont stockés dans le dossier Assets du projet Unity.

**Assets store** : Unity propose également un store en ligne ou des

développeurs et artistes vendent leur production. On y trouve des

template de projet, des sons , des objets 3D, des sprites (...).

Certains assets sont gratuits, d'autres sont payants.

[[[[https://assetstore.unity.com/]{.underline}](](https://assetstore.unity.com/%5D%7B.underline%7D%5D()[[[[[[[[[[[https://assetstore.unity.com/]]([https://assetstore.unity.com/%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C)](<](https://assetstore.unity.com/%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C)%5D()<https://assetstore.unity.com/%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>>)](<https://assetstore.unity.com/%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://assetstore.unity.com/%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://assetstore.unity.com/%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://assetstore.unity.com/%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://assetstore.unity.com/%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://assetstore.unity.com/%5C%5C%5C%5C%5C%5C%5C>)](<https://assetstore.unity.com/%5C%5C%5C>)](<https://assetstore.unity.com/%5C>))]([https://assetstore.unity.com/]{.underline}](https://assetstore.unity.com/)](https://assetstore.unity.com/%5D%7B.underline%7D%5D(https://assetstore.unity.com/)))

## **7- Prefabs**

**Définition**: Dans Unity, un prefab est un objet qui contient une

configuration d'assets, de propriétés et de composants que vous pouvez

réutiliser dans votre projet. Les prefab sont des assets qui vous

permettent de créer des objets complexes en les combinant avec d'autres

assets. Ils sont utiles pour créer des objets qui apparaissent plusieurs

fois dans votre jeu ou pour créer des objets complexes qui ont des

configurations similaires. Les prefabs vous permettent de modifier une

configuration d'objet unique et de mettre à jour tous les objets prefab

qui utilisent cette configuration. Vous pouvez également créer des

variantes de prefab pour créer des variations d'un objet de

préfabriqué.

Pour créer un prefab, il suffit de faire un drag and drop d'un objet de

votre scène vers la partie explorateur de projet en bas de l'écran.

Plus d'info sur les prefab : [[Unity - Manual: Prefabs

([unity3d.com](http://unity3d.com))]{.underline}](<https://docs.unity3d.com/Manual/Prefabs.html>)

**Démonstration**

manipulation de de prefab (propriété Scale) et intérêt sur les

modifications.

**C'est à vous :**

1. Dans votre scène, ajoutez un objet. GameObject>3Dobject>Cube

2. Dans l'inspector, modifiez certains paramètres de l'objet, par

exemple Transform>scale>y .

3. Renommez votre objet

4. Dans l'explorateur de projet, dans le dossiers Assets, créer un

nouveau dossier Prefabs

clic droit>create>new folder

5. Glisser/déposer votre objet dans le dossier prefab dans

l'explorateur de projet dans le bas de l'écran.

6. Faites ensuite un Glisser/déposer du prefab depuis l'explorateur de

projet vers votre scéne. Un nouvel objet avec le nom de votre prefab

apparaît dans la liste. Vous ne le voyez pas à l'écran car il a les

mêmes coordonnées que votre premier objet.

7. Changer légèrement la position d'un de vos deux objets dans

l'inspecteur afin de les différencier.

8. Dans votre explorateur de projet, sélectionnez votre prefab. Faites

une modification par exemple sur la "scale" de l'objet.

Qu'observez-vous ?

.......................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................

## **8- Materials**

**Définition** : Dans Unity, un material est un élément qui définit

l'apparence d'un objet dans une scène. Il contient des informations

sur la texture, la couleur, la brillance et d'autres propriétés

visuelles de l'objet. Ils sont appliqués aux éléments 3D, aux

particules, aux textes et à d'autres types d'objets dans Unity.

Les materials peuvent être créés, modifiés et appliqués à des objets

dans l'éditeur Unity.

Plus d'information sur la notion de material : [[Unity - Manual:

Materials

([unity3d.com](http://unity3d.com))]{.underline}](<https://docs.unity3d.com/Manual/Materials.html>)

**Démonstration**

Création d'un material avec texture

[[Textures • Poly Haven]{.underline}]([[[[[[[[[[[[https://polyhaven.com/textures]]([https://polyhaven.com/textures%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C)](<](https://polyhaven.com/textures%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C)%5D%5C()<https://polyhaven.com/textures%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>>)](<https://polyhaven.com/textures%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://polyhaven.com/textures%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://polyhaven.com/textures%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://polyhaven.com/textures%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://polyhaven.com/textures%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://polyhaven.com/textures%5C%5C%5C%5C%5C%5C%5C>)](<https://polyhaven.com/textures%5C%5C%5C>)](<https://polyhaven.com/textures%5C>)](<https://polyhaven.com/textures>))

[[[[https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh&t=318]{.underline}](](https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh&t=318%5D%7B.underline%7D%5D()[[[[[[[[[[https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh&t=318]]([https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C&t=318%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C)](<](https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C&t=318%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C)%5D()<https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C&t=318%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>>)](<https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C&t=318%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C&t=318%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C&t=318%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C&t=318%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C%5C>)](<https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh%5C%5C%5C%5C%5C%5C%5C&t=318%5C%5C%5C%5C%5C%5C%5C>)](<https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh%5C%5C%5C&t=318%5C%5C%5C>)](<https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh%5C&t=318%5C>))]([https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh&t=318]{.underline}](https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh&t=318)](https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh&t=318%5D%7B.underline%7D%5D(https://youtu.be/rNwEFVs4B4Y?si=Sg5CfRJwXKWBuyMh&t=318)))

**C'est à vous :**

1. Dans votre explorateur de projet, créez un dossier Materials

clic droit>create folder

2. Dans votre explorateur de projet, dans le dossier Materials créer un

nouveau material

clic droit>create> material

3. Renommez votre objet

4. Dans l'inspecteur sur la partie droite de votre interface, vous

voyez le détail de votre material.

5. Modifiez la couleur du material.

6. Dans votre explorateur de projet, sélectionnez votre prefab.

Remplacer le material par celui que vous venez de créer..

Qu'observez-vous ?

.......................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................

## **9- Scripts**

Nous avons vu que l'inspecteur d'objet détaille l'ensemble des éléments

de cet objet. Il permet aussi d'ajouter des components et des

**scripts**.

**Définition**:

Les scripts dans Unity sont des éléments de code qui vous permettent de

créer des fonctionnalités personnalisées pour votre jeu ou votre

application. Ils vous permettent de définir le comportement des objets,

de déclencher des événements de jeu, de modifier les propriétés des

composants et de répondre aux entrées utilisateurs. Les scripts sont

écrits en utilisant le langage de programmation C#. Vous pouvez créer

vos propres scripts ou utiliser des scripts préexistants pour ajouter

des fonctionnalités à votre projet.

Nous explorerons plus en détails la notion de script et les bases du C#

dans une autre séance de TP.

Plus d'informations sur les scripts : [[Unity - Manual: Creating and

Using Scripts

([unity3d.com](http://unity3d.com))]{.underline}](<https://docs.unity3d.com/Manual/CreatingAndUsingScripts.html>)

**Démonstration**

création d'un script "hello world";

**C'est à vous :**

1. Dans votre explorateur de projet, créez un dossier Scripts

clic droit>create folder

2. Dans votre explorateur de projet, dans le dossier Scripts créer un

nouveau script

clic droit>create script

3. Nommez votre script HelloWorld.cs

4. Dans l'inspecteur sur la partie droite de votre interface, vous

voyez le détail de votre script.

5. Faites un double clic sur votre script. Cela devrait ouvrir votre

IDE.

6. Dans votre IDE, au niveau du Start() de votre classe , ajoutez

"Debug.Log("hello world")".

7. Enregistrez

8. De retour sur l'interface de Unity, sélectionnez votre prefab, et

dans l'inspector sur la droite cliquez sur le bouton "add component"

pour sélectionner votre script "Hello World".

9. Affichez votre console dans la partie basse de l'écran. Activez

votre scène via le bouton play en haut de l'interface.

Qu'observez-vous ?

.......................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................

## **10- Animations**

**Définition**

Dans Unity, les animations sont des éléments qui vous permettent de

créer des mouvements et des actions pour les objets dans votre jeu ou

votre application. Les animations sont créées en utilisant des courbes

d'animation, des clips d'animation et des contrôleurs d'animation.

Les courbes d'animation sont utilisées pour définir les mouvements des

objets, telles que la position, la rotation et l'échelle.

Les clips d'animation sont des fichiers qui contiennent des

informations sur les mouvements et les actions des objets.

Les contrôleurs d'animation sont des éléments qui vous permettent de

contrôler les clips d'animation et de définir les transitions entre les

clips.

**C'est à vous :**

1. Dans votre explorateur de projet, créez un dossier Animations

clic droit>create folder

2. Dans votre explorateur de projet, dans le dossier Animations créer

une nouvelle animation

clic droit>create Animation

3. Dans le même dossier, créez un Animator Controller

4. Associez votre Animator Controller un de vos objet

5. Double cliquez sur votre Animator controller

![](:u[media/image7.png]){width="6.267716535433071in"

height="3.8333333333333335in"}

6. Glisser/déposer votre animation dans votre animator controller

7. Faites un double clic sur votre votre animation

![](:u[media/image1.png]){width="6.267716535433071in"

height="3.7222222222222223in"}

8. Sélectionnez votre objet dans la hiérarchie de scene sur la droite

de l'écran.

9. Vous pouvez maintenant ajouter une propriété sur la fenêtre de

l'animation.

10. Ajoutez une propriété, par exemple transform>rotation>y

> ![](:u[media/image17.png]){width="6.267716535433071in"

> height="3.7083333333333335in"}

11. Ajoutez une key frame et modifiez le paramètre dans cette key frame

12. Testez votre animation avec le bouton play.

## **11- Projet de Gallery / musée**

Nous allons réaliser une galerie virtuelle, un musée que nous pourrons

visiter. L'objectif est de pouvoir se promener dans le musée.

Si nous en avons le temps, nous déploierons ce projet sur casque de

réalité virtuelle Meta.

Pour construire cette galerie, nous devrons utiliser le package

ProBuilder de Unity.

**Démonstration**

Projet Gallery

**C'est à vous :**

### **11a- création de la gallery**

1. Tout d'abord il faudra installer "proBuilder", pour cela allez dans

le menu principal Window>package Manager

2. Faire une recherche sur probuilder, télécharger et installer le

package

![](:u[media/image14.png]){width="6.267716535433071in"

height="3.4027777777777777in"}

3. Une fois l'installation faite, nous allons créer un cube à l'aide

de proBuilder. Pour cela menu principal >

GameObject>ProBuilder>Cube

4. Renommer votre cube "gallery"

5. Sélectionner le cube et dans l'inspecteur , cliquez sur "Open

ProBuilder"

![](:u[media/image22.png]){width="6.267716535433071in"

height="3.8333333333333335in"}

6. Des outils apparaissent en haut du visualisateur de scene,

sélectionnez celui de droite "face selection".

7. Puis sélectionner des faces de telle sorte à agrandir votre Cube

faites en sort qu'il fasse au moins 4 unité de hauteur

![](:u[media/image12.png]){width="6.267716535433071in" height="4.0in"}

8. Puis changez d'outils pour le 3eme, "edge selection"

9. Sélectionnez une arête

10. Dans la fenêtre proBuilder, cliquez sur "select edge ring"

11. Cliquez ensuite sur "insert edge loop"

12. Vous pouvez déplacer le "edge Loop" si vous le souhaitez.

13. Changer d'outils pour le sélecteur de face, puis agrandir tout en

maintenant la touche shift.

14. Continuer autant de fois que nécessaire pour faire de votre cube une

gallery

15. Une fois la gallery modelée, sélectionnez la dans la scène puis

cliquer sur le l'option "Flip Normals" dans la fenêtre de proBuilder

16. Vous devriez observer que votre gallery devient "creuse".

### **11b- ajout de texture**

17. Vous pouvez maintenant sélectionner les murs de votre gallery pour y

ajouter un material

18. Une fois les murs modifiés, vous pouvez faire de même avec le sol de

votre gallery

19. Une fois le sol modifié, vous pouvez faire de même avec le plafond

de votre gallery

### **11c- Ajout d'un contrôle de la caméra**

20. Allez dans l'asset store et faites une recherche sur "Starter Assets - First Person Character Controller"

21. Ajoutez le à vos assets.

22. Dans le package Manager, téléchargez le package "Starter Assets - First Person Character Controller"

23. Supprimer la camera de votre projet dans la partie gauche (nous allons la remplacer par une autre)

24. Dans l'explorateur de projet, rendez-vous dans Assets>StarterAssets>FirstPersonController>Prefabs

25. Sélectionnez la "MainCamera", le "PlayerCapsule" et le

"PlayerFollowCamera" et les glisser/déposer dans votre scène vers la partie de gauche

26. Selectionnez l'objet "PlayerFollowCamera", dans l'inspector vous

pouvez voir le component "CinemachineVirtualCamera". Le paramètre

"Follow" est vide.

27. Glisser/déposer l'objet "playerCapsule" depuis la scène vers le

paramètre vide "Follow"

28. Lancez le player unity en cliquant sur le bouton play dans le centre

haut de l'écran.

29. Votre personnage peut se déplacer à l'aide du clavier/souris ou

d'une manette.

30. Vous observez que la caméra est trop près du sol. pour modifier

cela, stopez le player, retournez sur le component

"CinemachineVirtualCamera" de l'objet "PlayerFollowCamera", cliquez

sur "body" et modifiez la valeur Y du paramètre "Shoulder Offset" de

0 à 1.5

31. Relancez le player

Vous pouvez maintenant vous promener dans votre "gallery". Bravo !

Vous pouvez maintenant y ajouter des tableaux pour en faire un musée.

### **11d- Ajout de tableau**

1. Prenez une image de votre choix, par exemple un tableau de la

joconde

2. Dans votre explorateur de projet, créez un dossier "Images"

3. Glissez/Déposez votre image dans le dossier

4. Sélectionnez votre image et, dans l'inspector, modifiez son texture

type à Sprite 2D puis validez via le bouton "Apply"

5. Ajouter votre Sprite à votre hiérarchie de scène puis modifiez la

(position scale) afin de la positionner sur un mur.

Vous avez mis en place votre premier tableau.

Ajoutez en d'autres pour vous familiariser avec l'usage de unity.

## **12- Build and deploy projects**

**Démonstration**

build de projet pour déploiement sur PC

**C'est à vous**

1. menu File>Build settings

2. Cliquez sur le bouton "add open scene"

3. Cliquez ensuite sur le bouton "build"

4. Créez un dossier "build", sélectionnez le

le build se lance

5. Une fois terminé, vous pouvez lancer le fichier ".exe"

## **13- Git for unity project**

<https://github.com/github/gitignore/blob/main/Unity.gitignore>

# lab - C# Basics

**Objectifs**

- Comprendre les bases du langage C#, principalement pour Unity.
- Être capable d'écrire un programme C# de base, principalement pour Unity.

**Lessons**

- Hello world
- Variables et data types
- Classes et méthodes
- Conditions
- Boucles
- Debug.log
- Scripting

## **1- Hello world**

**Démonstration**

Un hello world dans le Start() d'un script. Affichage dans la console de Unity.

**C'est à vous :**

1.  Créez un nouveau projet
2.  Ajoutez un objet, par exemple un cube GameObject>3DObject>Cube
3.  Dans la partie explorateur de projet dans le bas de l'écran, dans le dossier Assets, créer un dossier Scripts
4.  Faites un clic droits dans le dossier pour créer un nouveau script qui se nommera "HelloWorld.cs"
5.  Sélectionner le cube dans la partie gauche de l'écran
6.  Le détail de l'objet apparaît sur la droite de l'écran dans l'inspector.
7.  Glisser/déposer le script "HelloWorld.cs" dans le détail de votre Cube.
8.  Faites un double clic sur votre fichier "HelloWorld.cs", votre IDE devrait s'ouvrir
9.  Dans l'IDE vous devriez voir:
10. Dans le Start(), ajouter la ligne suivante :
11. Sauvegarder et retourner sur Unity .
12. Cliquez sur le bouton Play situé au centre haut de l'écran.
13. Dans le bas de l'écran, cliquez sur l'onglet console. Que remarquez-

vous ?

## **2- Variables and data types**

### **2a- nommage des variables**

Les règles de nommage des variables en C# pour Unity sont importantes

pour maintenir un code lisible et cohérent. Voici quelques règles de

base pour le nommage des variables en C# pour Unity:

- Ne commence pas par un nombre et ne comprend pas d'espace
- Utilise la convention **camelCase**

### **2b- variable public et private**

Les deux principaux niveaux de visibilité des variables dans Unity sont

"**public**" et "**private**".

- Les variables publiques sont visibles dans l'inspecteur Unity,

tandis que les variables privées ne le sont pas.

- Les variables publiques peuvent être utilisées pour partager des

données entre des scripts différents, tandis que les variables

privées sont utilisées pour stocker des données internes à une

classe.

```js
private int health = 100;

public int speed = 10;
```

**Démonstration**

Initialisation d'une variable private et d'une variable public.

Visibilité des variables dans l'inspector.

**C'est à vous :**

1\. Reprenez votre script préalablement créé

2\. Ajouter deux variables après la déclaration de la classe et avant

l'appelle à la méthode Start().

3\. Sauvegardez votre fichier.

4\. Dans unity, sélectionnez l'objet auquel le script est associé.

qu'observez vous ?

En C# pour Unity, il existe deux autres niveaux de visibilité des

variables en plus de public et private: protected et internal.

- Les variables **protected** sont similaires aux variables private,

mais elles peuvent être accédées à partir des classes dérivées de la

classe dans laquelle elles ont été déclarées.

- Les variables **internal** peuvent être accédées à partir de

n'importe quelle classe dans le même assembly (ensemble de fichiers

.dll ou .exe).

### **2c- types de variables**

En C# pour Unity, il existe plusieurs types de variables que vous pouvez

utiliser pour stocker différentes sortes de données. Voici une liste des

types de variables les plus courants en C# pour Unity:

- int: utilisé pour les nombres entiers (par exemple, 1, 10, -5).
- float: utilisé pour les nombres décimaux (par exemple, 3,14, -0,5).
- bool: utilisé pour stocker des valeurs vraies ou fausses.
- string: utilisé pour stocker du texte (par exemple, "Bonjour,

Unity!").

- Vector2/Vector3: utilisé pour représenter des positions ou des

directions 2D/3D.

- Color: utilisé pour stocker des valeurs RGBA de couleur.
- GameObject: utilisé pour faire référence aux objets de jeu Unity.

Il existe également d'autres types de variables, tels que double, long,

short, byte, char, decimal, object, etc. Vous pouvez trouver plus

d'informations sur ces types de variables dans la documentation Unity.

Plus d'informations sur ces types de variable: <https://docs.unity3d.com/2019.3/Documentation/Manual/bolt-types.html>

**Démonstration**

Ajout de variables public de chaque type et visualisation dans

l'inspecteur.

**C'est à vous :**

1\. Reprenez votre script précédent.

2\. Ajoutez-y une variable de chaque type : int, float, bool, string,

Vector3, Color et GameObject, pensez à déclarer les variables en

public.

3\. Retournez dans unity voir le détails de l'objet auquel est associé

le Script dans l'inspector.

### **2d- les tableaux et les List**

Un tableau est une structure de données qui permet de stocker plusieurs

éléments de même type dans une seule variable. Les tableaux sont utiles

pour stocker des collections d'objets, tels que des positions de points,

des couleurs de pixels, des coordonnées de texture, etc

```js
using UnityEngine;

public class Example : MonoBehaviour

{

void Start()

{

// Create an array of 3 int

int[] values = new int[3];

// Set the values

values [0] = 5;

values [1] = 10;

values [2] = 15;

// Print the values

foreach (int value in values)

{

Debug.Log(value);

}

}

}
```

**Démonstration**

Création d'un tableau. Utilisation d'une boucle foreach dans le start

pour afficher le contenu du tableau dans la console.

**C'est à vous**

1\. Reprenez votre script précédent

2\. [Déclarez un tableau de taille 3.]{.mark}

3\. [Initiez les valeurs du tableau pour chaque index.]{.mark}

4\. [Faites une boucle foreach sur le tableau pour afficher le contenu

du tableau dans la console.]{.mark}

[Les List sont des tableaux à taille variable. Ils sont plus adaptés à

des manipulations mais nécessitent plus de ressources]{.mark}

```js
using UnityEngine;

public class Example : MonoBehaviour
{
    public List<GameObject> GameObjects= new List<GameObject>();


    void Start()
    {
        // Print the values
        foreach (GameObject gameObject in GameObjects)
        {
            Debug.Log(gameObject.name);
        }
    }
}
```

**C'est à vous**

1\. Reprenez votre script précédent

2\. Déclarez une List de GameObject

3\. Dans l'éditeur, ajoutez des GameObjects à la List

4\. Dans le script parcourir la liste pour afficher les noms des GameObject

### **2e- Constante**

En C# les constantes sont déclarées de la manière suivante :

```js
public const int Monts = 12;
```

## **3- Classes et méthodes**

### **3a- classe**

En C# une classe est un ensemble de méthodes et de variables qui

définissent un modèle d'objet.

Dans Unity, les classes sont utilisées pour créer des scripts qui

peuvent être attachés à des objets de jeu. Les scripts contiennent du

code qui définit le comportement de l'objet auquel ils sont attachés.

Les **conventions de nommage** des classes en C# recommandent

d'utiliser **PascalCase** pour les noms de classe. Essayez d'utiliser

un nom ou une phrase nominale pour le nom de la classe. N'utilisez pas

de préfixes et n'utilisez pas de traits de soulignement.

Le nom de la classe et le nom du fichier script créer doivent être les

mêmes.

Par exemple, vous pouvez créer une classe Player qui contient des

propriétés telles que la santé et la vitesse du joueur, ainsi que des

méthodes telles que Move() et Shoot() qui définissent le comportement du

joueur.

```js
public class Player : MonoBehaviour

{

public int health = 100;

public float speed = 10.0f;

void Update()

{

Move();

Shoot();

}

void Move()

{

// Code to move the player

}

void Shoot()

{

// Code to shoot a projectile

}

}
```

Dans l'exemple ci-dessus, la classe Player étend la classe MonoBehaviour.

Nous parlerons de la classe monobehaviour plus tard dans ce TP.

**Démonstration**

création d'une classe player avec deux variables.

**C'est à vous :**

dans votre explorateur de projet, dans le dossier Scripts; créer un

nouveau script que vous nommerez "Player.cs"

### **3b- méthode**

En C# Unity, une méthode est une fonction qui est définie dans une

classe et qui peut être appelée pour effectuer une tâche spécifique. Les

méthodes sont utilisées pour encapsuler la logique de traitement et pour

rendre le code plus modulaire et facile à comprendre.

Les méthodes en C# ont un nom, un type de retour (le cas échéant) et une

liste de paramètres. Elles sont déclarées avec un niveau d'accès

(public ou private)

### **Nommage**

Les conventions de nommage des méthodes en C# recommandent d'utiliser

**PascalCase** pour les noms de méthode. Essayez d'utiliser un verbe ou

une phrase verbale pour le nom de la méthode. N'utilisez pas de

préfixes et n'utilisez pas de traits de soulignement.

Par exemple, si vous créez une méthode pour calculer la somme de deux

nombres, vous pouvez l'appeler "AddNumbers" ou "CalculateSum". Si

vous créez une méthode pour afficher un message à l'utilisateur, vous

pouvez l'appeler "DisplayMessage" ou "ShowAlert".

### **Paramètre**

Comme dans d'autres langages que vous connaissez, les paramètres sont

des valeurs qui sont passées à la méthode lorsqu'elle est appelée.

### **Type de retour**

Le type de retour est la valeur renvoyée par la méthode après son

exécution. Si la méthode ne renvoie rien alors elle est décrite avec le

mot "void". Si elle renvoie par exemple un entier, elle est décrite avec

le mot int.

```js
public int AddNumbers(int a, int b)

{

int sum = a + b;

return sum;

}
```

```js
public void DisplaySumInLog(int sum){

Debug.Log("la somme est : "+sum);

}
```

**Démonstration**

Création de différentes méthodes dans le Start d'un script.

**C'est à vous :**

1.  Créez un nouveau script que vous nommerez SumScript.cs

2.  Ouvrez le script dans votre IDE

3.  Déclarez deux variables int en public

4.  Ajoutez deux méthodes à la classe SumScript.cs

    1.  une première pour additionner deux entiers entrés en paramètres et retourner la somme
    2.  une seconde pour faire un display d'un entier en paramètre

5.  Faites un appel à chacune de ses méthodes dans le start de votre script.

6.  Dans unity, associez le script à un objet.

7.  Dans l'inspector vous devriez voir votre script et deux champs d'entier.

8.  Vous pouvez modifier ses entiers, puis appuyer sur play pour lancer le programme. qu'observez vous dans la console du navigateur ?

## **4- Les conditions**

Comme dans les autres langages que vous connaissez, les conditions

permettent de faire des tests dans notre programme. L'intérêt dans

Unity est de créer des événements dans notre jeu lorsque ces conditions

sont remplies.

```js
using UnityEngine;

public class LiveScript : MonoBehaviour

{

public int life = 0;

// Start is called before the first frame update

void Start()

{

if (life > 0)

{

Debug.Log("I'm alive");

}

else

{

Debug.Log("I'm dead");

}

}

// Update is called once per frame

void Update()

{

}

}
```

**Démonstration**

Création d'une condition simple et manipulation de la variable via

l'inspector.

**C'est à vous :**

1.  Créez un nouveau script que vous nommerez LiveScript.cs

2.  Dans le script, initiez une variable public int life

3.  Dans le start, faites des vérifications de condition pour afficher

    un log en fonction de la variable life.

    1.  si life est supérieur à 0 alors on affiche dans les log "I'm alive"
    2.  dans les autres cas on affiche dans les log "I'm dead"

4.  Lancez le programme par le bouton play et observez la console.

5.  Modifier la valeur de life dans l'inspector

6.  Lancez le programme par le bouton play et observez la console. Qu'observez-vous ?

## **5- Boucles**

En C# pour Unity, les boucles sont utilisées pour répéter des opérations

identiques plusieurs fois. Les boucles les plus couramment utilisées en

C# sont for, while et do-while.

La boucle for est utilisée pour exécuter une série d'instructions un

nombre déterminé de fois. Voici un exemple de boucle for en C# pour

Unity:

```js
for (int i = 0; i < 10; i++)

{

// Code to execute

}
```

Dans cet exemple, la boucle for exécute le code entre les accolades 10

fois.

La boucle while est utilisée pour exécuter une série d'instructions

tant qu'une condition est vraie. Voici un exemple de boucle while en C#

pour Unity:

```js
while (condition) {
  // Code to execute
}
```

Dans cet exemple, la boucle while exécute le code entre les accolades

tant que la condition est vraie.

La boucle do-while est similaire à la boucle while, mais elle exécute le

code entre les accolades au moins une fois, même si la condition est

fausse. Voici un exemple de boucle do-while en C# pour Unity:

```js
do {
  // Code to execute
} while (condition);
```

Dans cet exemple, la boucle do-while exécute le code entre les accolades

au moins une fois, puis continue à l'exécuter tant que la condition est

vraie.

**Démonstration**

Dans le script précédent ajouter une boucle for, while et do while

**C'est à vous :**

1\. Dans le start du script précédent, ajoutez différentes boucles

2\. Cliquez sur le bouton "play" pour voir le résultat dans la console.

## **6- Debug.log**

La classe Debug est une classe de base en C# pour Unity qui permet de

visualiser des informations dans l'éditeur Unity.

Les méthodes exposées par cette classe peuvent aider à comprendre ou à

enquêter sur ce qui se passe dans votre projet pendant son exécution.

Par exemple, vous pouvez utiliser cette classe pour afficher des

messages dans la fenêtre de la console Unity, dessiner des lignes

visuelles dans la vue de scène et la vue de jeu, et mettre en pause

l'exécution de votre script dans l'éditeur Unity.

Voici quelques exemples d'utilisation de la classe `Debug` en C# pour

Unity:

```js
// Afficher un message dans la console Unity

Debug.Log("Hello, Unity!");

// Dessiner une ligne visuelle dans la vue de scène

Debug.DrawLine(Vector3.zero, Vector3.one, Color.red, 60);

// Mettre en pause l'exécution du script dans l'éditeur Unity

Debug.Break();
```

La classe Debug contient également d'autres méthodes utiles pour le

débogage, telles que

\- Debug.Assert() pour vérifier une condition et afficher un message

d'erreur si elle est fausse,

\- Debug.LogWarning() pour afficher un avertissement dans la console

Unity, et

\- Debug.LogError() pour afficher une erreur dans la console Unity.

Plus d'information sur la classe Debug : <https://docs.unity3d.com/ScriptReference/Debug.html>

**Démonstration**

Démonstration des différentes fonctions de la classe Debug

**C'est à vous :**

1\. Dans un nouveau Script, testez la méthode Debug.Drawline

2\. Pour visualiser le résultat, lancez le player unity.

## **7- Scripting**

Nous avons vu que chaque GameObject de Unity est composé de Component

visible dans l'inspecteur. Unity permet de créer vos propres components

en utilisant le scripting.

La structure de base d'un script est la suivante:

```js
using System.Collections;

using System.Collections.Generic;

using UnityEngine;

public class MonNouveauScript : MonoBehaviour

{

// Start is called before the first frame update

void Start()

{

}

// Update is called once per frame

void Update()

{

}

}
```

### **7a- namespace**

Un namespace est un moyen de regrouper des classes et des fonctions

connexes sous un même nom. Cela permet d'éviter les conflits de noms et

de faciliter la gestion du code. Par exemple, vous pouvez créer un

namespace appelé "MyGame" pour contenir toutes les classes et fonctions

liées à votre jeu. Vous pouvez ensuite accéder à ces classes et

fonctions en utilisant le préfixe "MyGame."

"System.Collections" est un namespace dans le cadre .NET qui contient

des interfaces et des classes qui définissent diverses collections

d'objets, telles que des listes, des files d'attente, des tableaux de

bits, des tables de hachage et des dictionnaires . Il fournit un moyen

d'organiser les données de manière structurée et d'effectuer des

opérations dessus.

Par exemple, la classe "ArrayList" dans "System.Collections" est un

tableau dynamique qui peut stocker des objets de n'importe quel type .

```js
namespace MyGame {

public class Controller1 : MonoBehaviour {

...

}

}
```

### **7b- MonoBehaviour**

"MonoBehaviour" est une classe dans Unity qui sert de base pour la

plupart des scripts. Elle fournit un ensemble de méthodes intégrées qui

sont appelées automatiquement au cours du cycle de vie d'un GameObject.

### **7c- Start**

La fonction Start() est une fonction intégrée dans les scripts Unity qui

est appelée lorsqu'un script est activé. Elle est appelée exactement

une fois dans la durée de vie du script et est utilisée pour initialiser

des variables ou des états qui doivent être configurés avant que le

script puisse s'exécuter.

### **7d- Update**

La fonction Update() est une fonction intégrée dans Unity qui est

appelée à chaque image. Update() est la fonction la plus couramment

utilisée pour implémenter tout type de script de jeu. Tous les scripts

MonoBehaviour n'ont pas besoin de Update(), mais si vous voulez mettre

à jour quelque chose chaque image, c'est là que vous le ferez.

**Démonstration**

Démonstration de l'utilisation de classe update

**C'est à vous :**

1\. Sélectionnez un objet présent dans votre scène.

2\. Ajouter lui un nouveau script que vous nommerez "move"

3\. Dans un premier temps , ajoutez la ligne suivante dans le "Start" du

script this.transform.Translate(Vector3.up);

4\. Lancez le player Que remarquez-vous ?

5\. Dans un second temps , ajoutez la ligne suivante dans le "Update" du

script this.transform.Translate(Vector3.up); Que remarquez-vous ?

# lab1 - Unity MonoBehaviour

![{width=474,height=auto}](attachments/input-system.jpg)— source: [Unity Blog](https://blog.unity.com/engine-platform/introducing-the-new-input-system)

Scripting is the programming approach in Unity. It allows us to have more control over GameObjects in a scene. This includes creating behaviors, interactions, and instantiating GameObjects at runtime. Unity supports different languages for scripting. But the native scripting language is C#.

You want to add different behaviors to GameObjects, like a car that runs, a plane that flies, etc. The way to do so is using scripting.

## Script component or **MonoBehaviour**

In Unity, a game object is a container of components. Components are the building blocks that apply different logic to objects. There are different types of components that we can apply to game objects.

**MonoBehaviour** is _the script component_ type. A script component will be then attached to a gameObject, and participate in the gameObject’s update loop (code that runs every fame).

## Creating a script

1.  Create a new scene called CubeMoverScene
2.  Create a new 3D Cube GameObject
3.  Position the cube in front of the camera
4.  Go to the script folder and create a C# Script called CubeMover
5.  Double-click the script. Unity will open it in your editor.

```js
using System.Collections; System.Collections.Generic;
using UnityEngine;

public class CubeMover : MonoBehaviour
{
    // Start callback will be called once at the start up of the script
    void Start()
    {

    }

    // Update callback will be called every frame
    void Update()
    {

    }
}
```

Unity requires that the name of the script file matches the name of the class of the script.

## Add logic to a script

Let’s modify the script:

```js
public class CubeMover : MonoBehaviour
{
    public Vector3 direction = Vector3.up;

    public float speed = 0.001f;

    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {
        var movement = direction * speed;
        this.transform.Translate(movement);
    }
}
```

- `Vector3` represents points and vectors in 3 dimensional space (x, y, z) (more info: <https://docs.unity3d.com/ScriptReference/Vector3.html>)
- `float speed = 0.001f` creates a floating number (notice `f`)
- `Transform (see: this.transform(...))`represents position, rotation, and scale of an object (more info: <https://docs.unity3d.com/ScriptReference/Transform.html>)

## Attach a script to an object

To attach a script to an object you can drag and drop the script on the object or drag and drop the script on the inspector editor of the object

All public variables declared in a script are visible in the inspector.

## Run the scene

Run the scene to see the effect of the script on the cube.

# lab10 - Unity Get-Find Component and Object

Script allows us to find and interact with the components of a gameObject.

## Using GetComponent

As its name suggests, GetComponent finds a component that is attached to a gameObject.

Following on our CubeMover script, let’s get the MeshRenderer attached to the Cube:

```js
void Update()
    {
// get MeshRenderer component. Notice GetComponent is a generic function that taks a type. It will get the first component
        var meshRenderer = GetComponent<MeshRenderer>();

        // Check to make sure that it's valid before we use it
        if (meshRenderer == null)
        {
            return;
        }

        var sineTime = Mathf.Sin(Time.time) + 1 / 2f;
        var color = new Color(sineTime, 0.5f, 0.5f);
        meshRenderer.material.color = color;

        var movement = direction * speed;

        movement *= Time.deltaTime;

        this.transform.Translate(movement);
    }
```

## Variants of GetComponent

There are different variants of GetComponent.

For information about them check Unity documentation: <https://docs.unity3d.com/ScriptReference/30_search.html?q=GetComponent>

## Using FindObjectOfType

Script allows us to find and interact with the objects of other gameObjects.

`FindObjectOfType`: find a random object by type in a scene

`FindObjectsOfType`: find all objects by type in a scene

These functions will,

- Return null if no object is found
- Return only active objects

```js
var mover = FindObjectOfType<Cube>();
```

## Optimization

It is often recommended to initialize variables only once in the Awake() or Start() callbacks. In our example, instead of calling `var meshRenderer = GetComponent<MeshRenderer>();` on each rerendener (Update), we can do it in Awake() or Start().

# lab2 - Unity Callbacks

## Callbacks and their order

Unity provides different callbacks with different timing.

- Start: called once on the first frame when the script is active
- Update: called every frame
- Awake: called once before the start callback (best for initializations)
- LateUpdate: called every frame after the Update callbacks

## Frame rate-independent behavior

The Update callback runs every frame, depending on the frame rate of the project (frame rate).

Sometimes we need to control the Update. In our CubeMover example, the translation speed will differ depending on the frame rate, which might cause inconsistencies between devices. We can control for this by normalizing the behavior using Time.deltaTime:

```js
void Update();
{
  var movement = direction * speed;

  movement *= Time.deltaTime;

  this.transform.Translate(movement);
}
```

- `Time.deltaTime`: represents the amount of time elapsed since the last frame.
- `movement *= Time.deltaTime`: represents a distance over time (not a fixed distance).

# Project - Unity Physics and User Input — Racing Car

# Labs - Unity C# — Basics

# lab3 - Unity GameObject

## Manipulating gameObjects at runtime

**GameObject** class represents any object that can exist in a **Scene.**

It provides methods to work with the scene’s object in code.

In a previous lab, we created a script that we attached using drag and drop or the “Add Component” button (in the Inspector) to a grameObject. Unity allows us to do the same using scripting.

Follow these steps to create a gameObject and attach a script to it at runtime:

1.  Create an empty gameObject in the scene
2.  Create a script MyGameObjectScrip
3.  Add the below code to the script
4.  Run the project

```js
public class MyGameObjectScript : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        // A new GameObject
        GameObject myObject = new GameObject("MyGameObject");

        // Add script to the GameObject
        myObject.AddComponent<MyGameObjectScript>();

        // Get Transform component of the GameObject
        Transform myTransform = myObject.transform;

        // Log info about the GameObject
        Debug.Log("Name: " + myObject.name);
        Debug.Log("Position: " + myTransform.position);
    }

    // Update is called once per frame
    void Update()
    {
        // Perform actions in each frame
    }
}
```

# lab4 - Unity Transform

## Accessing and manipulating Transform component

In Unity Transform is the component that represents: the position, rotation, and scale of an object. In scripts, Transfrom is exposed as an API to work with transform components.

All gameObjects have a transform component attached to them.

```js
public class TransformExample : MonoBehaviour
{
    // Reference to another GameObject
    public GameObject targetObject;

    // Start is called before the first frame update
    void Start()
    {
        // Accessing the Transform component of the current GameObject
        Transform myTransform = transform;

        // Check if the targetObject is not null
        if (targetObject != null)
        {
            // Accessing the Transform component of the targetObject
            Transform targetTransform = targetObject.transform;

            // Perform operations with transforms
            myTransform.position = targetTransform.position;
            myTransform.Rotate(Vector3.up, 45f);
        }
    }

    // Update is called once per frame
    void Update()
    {
        // Perform actions in each frame
    }
}
```

# Unity C# Scripting Basics

# lab5 - Unity Vector

In Unity we use vectors to manipulate positions, directions, and distances of objects in the scene. There are different classes in unity to work with vectors.

**Vector2:** <https://docs.unity3d.com/ScriptReference/Vector2.html>

**Vector3:** [https://docs.unity3d.com/ScriptReference/Vector3.html](https://docs.unity3d.com/ScriptReference/Vector2.html)

**Vector3.magnitude:** (distance to (0,0,0)) [https://docs.unity3d.com/ScriptReference/Vector3-magnitude.html](https://docs.unity3d.com/ScriptReference/Vector2.html)

**Vector3.Dot:** <https://docs.unity3d.com/ScriptReference/Vector3.Dot.html>

`Vector3`, a commonly used classes, represents points and vectors in 3 dimensional space (x, y, z) (more info: <https://docs.unity3d.com/ScriptReference/Vector3.html>)

```js

public class CubeSpinner : MonoBehaviour {

    float speed = 50.0f;

    void Update() {
      transform.Rotate(Vector3.right * Time.deltaTime * speed);
    }
}
```

# lab6 - Unity Time

In Unity and generally, in all computer graphics, images are rapidly (re)-rendered to give the impression of movement and smoother change.

Let’s consider the analogy of a **flipbook**. Each page of the flipbook is like a frame in a video game. When you flip through the pages quickly, the images appear to move.

**Frame rate** is how many times you flip through the flipbook each second. A higher frame rate means the images appear to move smoothly.

**Time.deltaTime** is like the amount of time between each page flip. It tells you how long it took to draw the current frame and get ready to draw the next one.

**Why do we need to use Time.deltaTime?**

Sometimes, we want things in our games to move at a constant speed, no matter how fast or slow the computer is running (**fps-independent**). For example, we might want a car to move at 50 miles per hour no matter how many frames per second the game is running.

To do this, we use Time.deltaTime to tell the car how far it should move each frame (**distance over time**). For example, if Time.deltaTime is 0.016 seconds, then we would tell the car to move 0.8 miles (50 miles per hour \* 0.016 seconds per hour).

Here is an example of how to use Time.deltaTime to move a Cube:

```js
public class CubeMover : MonoBehaviour {

    public float speed = 50;

    void Update() {
        transform.Translate(speed * Time.deltaTime * Vector3.forward);
    }
}
```

# lab7 - Unity Random

In Unity, we often needs to generate random data. For example, games rely on randomness to have more dynamic and/or realistic scenarios and effects.

`Random` is an important class for random data in unity. It is part of UnityEngine.Random.

```js
public class RandomScript : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        // Generating a random number between 0.0 and 1.0
        float randomValue = Random.value;

        // Generating a random integer between 1 and 10
        int randomInt = Random.Range(1, 11);

        // random floating point
        float extraHeight = Random.Range(0.5f, 1.5f);
    }

    // Update is called once per frame
    void Update()
    {
        // Perform actions in each frame
    }
}
```

Unity’s Random class is kind of “global” random values generator per game.

Sometime, we might need independant random values generator. For this we can use C# native Random class, which is part of System.Random. Here is an example that generate random indices:

```js
List<int> RandomizeIndices(int indicesCount, int intCount)
    {
        // Create a random number generator
        System.Random random = new System.Random();


        List<int> indices = new List<int>();

        // Loop until three items are selected
        while (indices.Count < indicesCount && indices.Count < intCount)
        {
            // Generate a random index
            int index = random.Next(intCount);

            // If the index has not been selected before, add it to the HashSet
            if (!indices.Contains(index))
            {
                indices.Add(index);
            }
        }

        return indices;
    }
```

# lab8 - Unity Singleton

Sometimes in Unity, we need to create a class that is instantiated only once. We call this type of class a `singleton`. Typical use cases for singleton classes are scene managers and spawners.

```js
public class GoalManager : MonoBehaviour
{
    public static GoalManager instance = { get; private set; };

    void Awake()
    {
      if (Instance != null)
        {
            Destroy(this);
        }
        else
        {
            Instance = this;
        }
    }

    public void OnInit()
    {
        Debug.Log("[GoalManager:Singleton] init");
    }

    // Accessing methods
    // GoalManager.instance.OnInit();
}
```

# lab9 - Unity Debug

Debugging is an essential skill for any programmer, and it's especially important for game developers in Unity. When you're working on a game, you're constantly adding new features and fixing bugs. Debugging helps you find and fix those bugs quickly and efficiently.

Unity provides several debugging tools

**Using Unity Debug Mode**

In Unity, you can debug C# code using Unity debug mode. You can learn more about it here: <https://docs.unity3d.com/Manual/ManagedCodeDebugging.html>.

**Using the Console Window**

1.  Open the Console window by clicking on the Window menu and selecting General | Console.
2.  Use the Debug.Log() method to print debug messages to the Console window.
3.  Observe how the debug messages are printed to the Console window as the code executes.

```js
public class DebugScript : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        // Generating a random number between 0.0 and 1.0
        float randomValue = Random.value;

        // Generating a random integer between 1 and 10
        int randomInt = Random.Range(1, 11);

        // Output random values
        Debug.Log("Random Value: " + randomValue);
        Debug.Log("Random Integer: " + randomInt);

        // Debugging information
        Debug.Log("This is a debug message.");

        // Printing a formatted message
        Debug.LogFormat("Random Value: {0}, Random Integer: {1}", randomValue, randomInt);
    }

    // Update is called once per frame
    void Update()
    {
        // Perform actions in each frame
    }
}
```

# lab - C# GameObjects Behaviors

Designing Extended Reality Applications Using Unity

**Objectifs**

- Apprendre à travailler avec des assets
- Comprendre les collisions.

**Leçons**

- Manipuler des assets avec des scripts
- User Input
- Rigidbodies
- Colliders
- Box, Sphere, Capsule

## **1- Cube, Sphere, Capsule**

**Rappel** : Dans Unity, un GameObject est un objet fondamental qui

représente des personnages, des accessoires et des décors dans une

scène. Les GameObjects sont des conteneurs pour les components qui

définissent leur comportement et leur apparence.

Les GameObjects peuvent être créés directement dans Unity ou importés à

partir de logiciels de modélisation 3D tiers. Les objets primitifs tels

que le cube, la sphère et la capsule peuvent être créés directement dans

Unity via le menu GameObject > 3D Object.

Ces objets sont des formes de base qui peuvent être utilisées pour créer

des objets simples dans Unity. Ils sont souvent utilisés comme

placeholders pour les modèles plus complexes ou pour les tests de

fonctionnalités.

- Le cube est une forme simple qui peut être utilisée pour créer des

murs, des boîtes, des marches et d'autres objets similaires.

- La sphère est utile pour représenter des balles, des planètes et des

projectiles.

- La capsule est souvent utilisée pour représenter des objets

cylindriques tels que des poteaux, des tuyaux et des roues.

**Démonstration**

Ajouter des sphères, capsules, et cubes dans un nouveau projet.

Composition des objets de base.

**C'est à vous :**

1\. créez un nouveau projet

2\. ajouter une sphère à votre scène

3\. ajouter un cube à votre scène

4\. ajoutez une capsule à votre scène

## **2- User Input**

La notion de user input dans Unity fait référence à la manière dont les

utilisateurs interagissent avec un jeu ou une application. Les entrées

utilisateur peuvent inclure des actions telles que cliquer sur un

bouton, appuyer sur une touche du clavier, toucher l'écran d'un

appareil mobile, etc.

Unity fournit une classe appelée \`Input\` qui permet de lire les axes

configurés dans les entrées de jeu conventionnelles et d'accéder aux

données multi-touch/accéléromètre sur les appareils mobiles. Pour lire

un axe, utilisez \`Input.GetAxis\` avec l'un des axes par défaut

suivants: "Horizontal" et "Vertical" sont mappés sur le joystick, A,

W, S, D et les touches fléchées.

Plus d'information sur la classe Input: [[Unity - Scripting API: Input

(unity3d.com)]{.underline}]\(<https://docs.unity3d.com/ScriptReference/Input.html>)

**Démonstration**

Utilisation de user input dans un script.

**C'est à vous :**

1\. Créez un nouveau Script MoveController.cs

2\. Dans le script ajouter la ligne ci-dessous

![]\(:u[media/image2.png]){width="4.958333333333333in"

height="0.9479166666666666in"}

3\. Ajoutez le script à un de vos objets

4\. Lancez le player Unity

5\. Appuyez sur les flèche gauche et droite de votre clavier.

Que remarquez-vous ?

.................................................................................................................................................................................................................................................................................................................................................................................

**# 3- Rigidbodies**

Dans Unity, un Rigidbody est un composant qui permet à un objet de se

comporter sous le contrôle de la physique. Il permet d'interagir avec

la physique de vos objets et de simuler la physique du monde réel.

Les Rigidbodies permettent de contrôler la position et la rotation d'un

objet en utilisant la simulation physique. Les objets avec un Rigidbody

appliquent des forces et des impulsions en réponse aux collisions et aux

interactions physiques avec d'autres objets.

Plus d'information sur rigidbody: [[Unity - Scripting API: Rigidbody

(unity3d.com)]{.underline}]\(<https://docs.unity3d.com/ScriptReference/Rigidbody.html>)

**Démonstration**

Ajout de Rigidbody aux trois objets. jouer avec les masses, la gravité

**C'est à vous :**

5\. Ajoutez des RigidBodies aux 3 objets préalablement créés

6\. Lancez le player Unity

Que remarquez-vous ? .................................................................................................................................................................................................................................................................................................................................................................................

7\. Pour chacun des objets, désactivez la notion de gravité dans le

component "RigidBody"

8\. Lancez le player Unity

Que remarquez-vous ?

.................................................................................................................................................................................................................................................................................................................................................................................

## **4- Colliders**

Dans Unity, un Collider est un composant qui permet de gérer les collisions entre les objets. Les colliders sont des formes invisibles qui sont attachées aux objets et qui définissent leur forme pour les collisions physiques. Il existe plusieurs types de colliders dans Unity, chacun adapté à des formes d'objets spécifiques. Les types de colliders les plus courants sont les suivants:

- Box Collider: Un collider en forme de boîte qui gère les collisions pour les objets cubiques.
- Sphere Collider: Un collider en forme de sphère qui gère les collisions pour les objets sphériques.
- Capsule Collider: Un collider en forme de capsule qui gère les collisions pour les objets cylindriques

**Démonstration**

Désactivation du collider.

**C'est à vous :**

9\. Désactiver le collider de la sphere

10\. Lancer le player Unity

11\. Faites bouger le cube pour qu'il entre en collision avec la sphère

et la capsule

Que remarquez-vous ?

## **5- project racing car**

### **Création du projet**

1\. Dans le unity HUB, créez un nouveau projet qui se nommera

"project_car_racing" avec le template "3D core"

2\. Récupérez le zip Prototype1 - Starter Files.zip sur moodle

3\. importez les assets dans unity, depuis le menu principal ,

sélectionnez

Assets > Import Package > Custom Package

sélectionnez Prototype-1_Starter-Files.unitypackage file

4\. Dans la fenêtre d'explorateur de projet, ouvrez la scène Prototype1.

### **Ajout de véhicule**

1\. Dans la fenêtre d'explorateur de projet, ouvrez Assets > Course

Library > Vehicles

2\. sélectionnez un véhicule et faites un drag and drop du véhicule sur

la route dans la visualisation de la scène.

3\. Si votre véhicule est sélectionné dans la scène et que votre curseur

de souris et sur la prévisualisation de la scène, un appui sur la

touche "F" permet de faire un focus sur le véhicule.

4\. Vous pouvez ensuite utiliser la molette pour zoomer et dezoomer .

5\. La touche alt + clic gauche de la souris permet de tourner autour de

l'objet

6\. La touche alt + clic droit + molette permet de zoomer/dézoomer sur

l'objet

### **Ajout d'obstacle**

1\. Dans la fenêtre d'explorateur de projet, ouvrez Assets > Course

Library > Obstacle

2\. Faire un drag an drop de l'obstacle dans le visualiseur de la scène

ou dans la hiérarchie de la scène

3\. Dans l'inspector, en haut à gauche du component transform, cliquez

sur les 3 petits point pour afficher plus d'options

4\. Selectionnez Reset Property > position

5\. Puis dans l'inspector , modifiez directement les propriété de la

position avec les valeurs x=0, y=0, z=25

6\. Renommer les deux objets ajoutés "Vehicle" et "Obstacle". Pour cela,

clic droit sur l'objet>Rename

### **Camera**

1\. Sélectionnez la caméra dans la hiérarchie et appuyez sur "F" pour

mettre le focus dessus

2\. Appuyez sur le bouton play pour faire fonctionner le jeu, appuyez de

retour pour le stopper

3\. Utilisez les outils pour repositionner la caméra et la faire tourner

de telle sorte à ce qu'elle soit derrière le véhicule.

### **Script**

1\. Dans l'explorateur de projet, créer un nouveau dossier "Scripts"

2\. Dans le dossier que vous venez de créer, créez un nouveau Script que

vous appellerez "PlayerController"

3\. Faite un glisser déposer du script sur le véhicule

4\. Sélectionnez le véhicule pour vous assurez que le script y est bien

associé

5\. Faite un double clic sur le script dans l'explorateur de fichier

pour l'ouvrir dans votre IDE

6\. Dans le Update du script, ajouter un commentaire

```js
void Update();

{
  //move the vehicle forward
}
```

7\. Sous votre commentaire, tapez transform.Translate(0,0,1);

à chaque frame, l'objet va avancé de 1 sur l'axe z.

```js
void Update();

{
  //move the vehicle forward

  transform.Translate(0, 0, 1);
}
```

8\. Sauvegardez le script et lancez le jeu dans Unity

Qu'observez-vous ?

9\. Dans le script, remplacez les coordonnées (0,0,1) par Vector3.forward sauvegardez le script et lancez le jeu dans Unity

Qu'observez-vous ?

10\. Le véhicule roule un peu vite, nous allons adapter la vitesse. Pour

cela nous allons utilisez la classe Time

```js
void Update();

{
  //move the vehicule froward

  transform.Translate(Vector3.forward * Time.deltaTime * 20);
}
```

11\. Sauvegardez le script et lancez le jeu dans Unity

Qu'observez-vous ?

### **Rigidbody**

1\. Sélectionnez le véhicule, puis dans l'inspecteur cliquez sur "add

component" et ajoutez un "RigidBody"

2\. Faites de même avec l'obstacle

3\. Modifiez la valeur "Mass" des deux components RigidBody comme si il

s'agissait de Kilogramme

4\. Lancez le jeu

Qu'observez-vous ?

## **Duplication d'obstacle**

1\. Dans la hiérarchie de la scene, sélectionnez l'obstacle, glisser le

en bas de la hiérarchie

2\. Faites ensuite un Ctrl + D pour dupliquer l'élément. et modifier la

valeur Z de la position de l'obstacle pour le déplacer.

3\. Répétez les manipulations plusieurs fois pour créer plusieurs

obstacles.

4\. Lancez le jeu

## **Ajout d'une variable pour la vitesse du véhicule**

1\. Dans le script PlayerController, ajouter une variable public de type

float et de nom speed et de valeur 20.

2\. Dans l'appel à la méthode Translate remplacez le nombre 20 par la

variable speed.

3\. Sauvegardez le script et lancez le jeu

## **Créez un nouveau Script pour la camera**

1\. Dans le dossier scripts, créer un nouveau script du nom de

"FollowPlayer" et associez le à la camera.

2\. Dans le script ajouter une variable public de type GameObject et de

nom player

3\. Dans le Update du script, associez la position du player à la

position de la camera.

```js
public class FollowPlayer : MonoBehaviour

{

public GameObject player;

// Start is called before the first frame update

void Start()

{

}

// Update is called once per frame

void Update()

{

transform.position = player.transform.position;

}

}
```

4\. Sauvegardez le script, puis dans Unity faites un drag an drop du

véhicule dans le script que vous venez de créer.

5\. Lancez le jeu

Qu'observez-vous ?

6\. Pour éviter que la camera soit placée trop près du sol, nous allons

la décaler légèrement. Il s'agit d'ajouter d'un Offset à la camera.

Dans le script FollowPlayer, modifiez la position de la manière

suivante.

```js
void Update();

{
  transform.position = player.transform.position + new Vector3(0, 5, -7);
}
```

7\. Sauvegardez le script et lancez le jeu

Qu'observez-vous ?

8\. Pour avoir un code "plus propre", ajouter un variable private Vector3 offset pour y mettre les valeurs du offset. private Vector3 offset = new Vector3(0, 5, -7);

```js
transform.position = player.transform.position + offset;
```

9\. La caméra suit le véhicule mais le suivi est un peu saccadé. Pour y

remédier nous allons faire le suivi dans le LateUpdate plutôt que

dans le update

**Information** :

La fonction Update est appelée une fois par image et est utilisée pour effectuer des mises à jour de logique de jeu générales telles que la gestion des entrées utilisateur, le mouvement d'objets, etc.

La fonction LateUpdate est appelée une fois par image après que toutes les fonctions Update ont été appelées. Elle est couramment utilisée pour les tâches liées à la caméra, telles que le suivi en douceur d'un objet cible ou l'exécution d'actions dépendantes d'autres mises à jour

```js
void LateUpdate();

{
  transform.position = player.transform.position + offset;
}
```

10\. Sauvegardez le script et lancez le jeu

Qu'observez-vous ?

### **Ajout de contrôle du véhicule**

1\. Dans le script PlayerController, ajouter une variable public de type

float et de nom turnSpeed

2\. Dans le update de ce même script ajouter cette ligne

```js
void Update();

{
  //move the vehicule forward

  transform.Translate(Vector3.forward * Time.deltaTime * speed);

  transform.Translate(Vector3.right * Time.deltaTime * turnSpeed);
}
```

3\. Sauvegardez le script et lancez le jeu.Utilisez le slider de la

variable turnSpeed pour aller vers la droite ou la gauche.

## **Input utilisateur**

1\. Dans le menu principal de unity. edit>Project Settings,

sélectionnez input Manager puis explorez les différents "axes".

2\. Dans le PlayerController.cs Script ajoutez une nouvelle variable

public de type float et de nom horizontalInput

3\. Puis dans le update, associez la valeur de Input

GetAxis("Horizontal") à la variable horizontalInput.

4\. Enfin, ajoutez la variable au paramètre passé dans la méthode

translate quoi permet la direction comme ci-dessous

```js
void Update();

{
  horizontalInput = Input.GetAxis("Horizontal");

  //move the vehicule forward

  transform.Translate(Vector3.forward * Time.deltaTime * speed);

  transform.Translate(
    Vector3.right * Time.deltaTime * turnSpeed * horizontalInput
  );
}
```

5\. Sauvegardez le script et lancez le jeu

Qu'observez-vous ?

6\. De la même manière, nous allons gérer la vitesse du véhicule.

créez une variable public float forwardInput;

7\. Dans le update, associez lui la valeur de Input.GetAxis("Vertical")

et ajoutez la variable dans le calcul du paramètre passé à la

méthode Translate qui gère l'avancement du véhicule.

```js
void Update();

{
  horizontalInput = Input.GetAxis("Horizontal");

  verticalInput = Input.GetAxis("Vertical");

  //move the vehicule forward

  transform.Translate(Vector3.forward * Time.deltaTime * speed * verticalInput);

  transform.Translate(
    Vector3.right * Time.deltaTime * turnSpeed * horizontalInput
  );
}
```

8\. Sauvegardez le script et lancez le jeu

Qu'observez-vous ?

### **Rotation**

la voiture avance , va à gauche et à droite. mais elle ne tourne pas ,

elle glisse.

Nous allons faire en sorte que la voiture tourne.

1\. Reprenez votre script PlayerController

2\. Supprimez la ligne permettant de tourner à gauche ou à droite et

remplacez là par un appel à la méthode transform.Rotate() avec les

paramètres ci-dessous.

```js
void Update()

{

horizontalInput = Input.GetAxis("Horizontal");

verticalInput = Input.GetAxis("Vertical");

//move the vehicule forward

transform.Translate(Vector3.forward * Time.deltaTime * speed*

verticalInput);

//transform.Translate(Vector3.right * Time.deltaTime * turnSpeed *

horizontalInput);

transform.Rotate(Vector3.up,

turnSpeedhorizontalInputTime.deltaTime);

}
```

3\. Sauvegardez le script et lancez le jeu

Qu'observez-vous ?

### **Nettoyage du projet**

Il s'agit ici d'avoir un projet lisible et un code propre.

1\. Dans la hiérarchie du projet, ajouter un objet vide GameObject>create empty

2\. Nommez cet objet Obstacles (au pluriel).

3\. Sélectionner tous vos objets "obstacle" et faites un drag and drop

vers l'objet vide que vous venez de créer.

4\. Dans votre code, initialisez vos variables avec des valeurs.

5\. Les variables qui ne nécessitent pas d'être public doivent passer en private.

6\. Si besoin, ajoutez des commentaires.

## **6- Pour aller plus loin**

Le projet que vous venez de réaliser est issu des cours en ligne de

Unity. Si vous en avez le temps, ajoutez les fonctionnalités décrite sur la

page : <https://learn.unity.com/tutorial/bonus-features-1-share-your-work?uv=2021.3&projectId=5caccdfbedbc2a3cef0efe63>

# Unity XR Concepts - Part 1

# Hello MR Unity

## lab1: XR Design Space

**XR Design Space**

The goal of this unit is try out various MR apps, and to complete the options for each dimension of the XR design space, you can add dimensions if needed

- Navigation
- Interaction
- Modality
- Sensing
- 3D Processing and Rendering

**Testing students apps**

- Aquarium, …

**Testing Unity XR interaction samples**

- Clone :\*\* **[**:u[GitHub - Unity-Technologies/XR-Interaction-Toolkit-Examples]\*\*](https://github.com/Unity-Technologies/XR-Interaction-Toolkit-Examples)
- Deploy and test the scene

**Testing Unity MR template**

- Create an app using the default MR template
- Deploy and test the scene

**Testing Unity collab template**

- Create an app using the collaborative template (MR Multiplayers)
- Deploy and test the scene

## lab2: Setting up a sample VR scene

The goal of this unit is to set up a sample VR environment and import, and animate a model inside the environment.

**Setting up a sample VR scene**

Todo: share the models with the students

[:u[https://drive.google.com/file/d/1maIKrl0GAH8nef11funqlDx_8MMH_d6i/view?usp=drive_link]](https://drive.google.com/file/d/1maIKrl0GAH8nef11funqlDx_8MMH_d6i/view?usp=drive_link)

- Create a new project using the VR template
- Deploy and test the scene
- Drag and drop the Models folder inside Assets
- Add the model Dolphin_HL_Ready to the scene
- Adapt the Transform of the model

Notice that the materials of the model are not working fine, and change their Shader into, for example, **Universal Render Pipeline/Lit**

- Deploy and test the scene
- Notice that the model is not animated, it would be better if the model is animated
- Add Animator component to the model
- Locate the Dolphin_Controller (inside Models/Animations/Dolphin_Anim)
- Drag and drop the Dolphin_Controller into Controller slot of Animator component
- Deploy and test the scene

## lab3: Setting up a lever

**Setting up a lever**

![{width=605,height=auto}](attachments/Screenshot-2025-12-05-at-14.07.25-i6zi6pad11ccluyr.png)

Import this package:

**Ne pas importer** : [:u[https://drive.google.com/file/d/1o14\_\_6NyXJ_yZSncXqwjER-VyDfEneQN/view?usp=drive_link]](https://drive.google.com/file/d/1o14__6NyXJ_yZSncXqwjER-VyDfEneQN/view?usp=drive_link)

- Aller dans XR-Interactions-Exemples

- Chercher “Lever”

- Clic droit sur le prefab

- “Export package…”

- Décocher “Include all scripts”

- Enregistrer quelque part sur son pc

- Retourner sur MR-Template

- Dans assets, clique droit puis import package > custom package

- Sélectionner l’export du levier précédemment fait

- Add a GameObject Station to the scene.

- Reset the transform of the Station GameObject

- Add a cube to the station. The cube will be the base of the station.

- Add **lever** prefab (pas le model) to the scene (search in assets by “lever”).

- Make sure that the lever is well scaled and placed on the top of the base (cube).

- Analyze the script **XR Lever**, attached to Lever, in particular, the function **onLeverActivate**.

- Add a Particle System that releases particles when the **lever is activated**.

  - create new empty game object
  - rename it particules
  - right click on it
  - go to effects => particules system
  - deactivate play on awake or it will play as soon as the project is started

- Stops particles when the lever is deactivated, dans les paramètres du levier :

  - OnLeverActivate, faire glisser le particle system, mettre [ParticleSystem.play](http://ParticleSystem.play)
  - OnLeverDeactivate, faire glisser le particle system, mettre ParticleSystem.stop

PS: “Si le levier ne marche pas, vérifier que le stickhandle est dans le slot du handle du lever”

## lab4: Setting up a new MR scene

The goal of this unit is to set up a new MR scene based on the Unity MR template, configure controllers, hands, and hand menu with passthrough.

**Setting up a new MR scene**

- Create a new project using The Mixed Reality template

- Create a folder Prefabs inside Assets

- From the MR template default scene, create the following prefabs, for left/right controllers, left/right hands, their stabilizers, Turn, Move, Climb, Teleportation, Environment

  - Localize into the GameScene all the listed assets
  - Open into Prefabs mode

Hint1: drag and drop a gameObject inside the Prefabs folder to create a prefab
Hint2: you might need to use Context Menu > Prefab > Open Asset In Isolation

- Create a new scene

- Delete main cameraX

- Add XR Origin (VR) rename it to XR Origin (XR Rig)

- Add AR Session rename it XR Session

- Update the the component Tracked Pose Driver of Main Camera gameObject using the following:

  - Use “reference” instead of action for Position Input, Rotation Input, and Tracking State Input

- Then, click on the donut of each slot and use XRI Head/Position, XRI Head/Rotation, XRI Head/Tracking State respectively

**Setting up controllers**

- Add left/right controller (from the prefabs)
- Build and test the scene

## lab5: Setting up hands

- Add left/right hand (from the prefabs)

- Open XR Origin and add to it the following components:

  - Input Action Manager
  - XR Input Modality Manager (gère le switch entre le controller et les mains)
  - Character Controller

- Set up left / right controllers as well as the hands in the XR Input Modality Manager

- Build and test the scene

## lab6: **Setting up hand menu**

![{width=497,height=auto}](attachments/Screenshot-2025-12-05-at-14.07.34-hvxl2614mkudvulj.png)

A technique that allows the user to quickly bring up a hand-attached UI. It is accessible anytime. It can be shown and hidden easily and is great for quick actions.

- Add an empty gameObject called: XR Hand Menu
- Make sure to reset the transform of the XR Hand Menu
- Search for HandMenuRig among the assets and add it to XR Hand Menu
- Inside Follow GameObject add the following SpatialPanelScroll (search for SpatialPanelScroll in the assets) set scale to 0.000375
- Add Main Camera to the slot in the SpatialPanelScroll
- Make sure that the Transform of XR Hand Menu and HandMenuRig are reset
- Build and test the scene

## lab7: Setting up passthrough

- Expand SpatialPanelScroll and locate the gameObject “Content” (it is inside “Viewport”)
- Search for ListItemBooleanToggle in the assets and add it to the Content gameObject
- Create an empty gameObject called “XR Environment”
- Reset the Transform of XR Environment
- Search for the prefab “Environment” and add it to XR Environment
- Add component FadeMaterial to the Environment
- Locate “Boolean Toggle” inside ListItemBooleanToggle
- Inside the “Toggle” component of “Boolean Toggle” locate “On Value Changed”, then, drag the Environment model under the “Runtime Only” then in the next slot, select FadeMaterial.FadeSkybox
- Build and test the scene

“Tout ce qui est lié au player doit être dans l'arborescence de caméra offset.”

Toujours tout vérifier dans l’inspecteur et voir s' il n’y a pas des scripts dans des scripts.

The background of the passthrough will be black, to make it transparent, perform the following:

- In the Main Camera, locate the Environment Panel in the inspector, then make the background color: solid color with: 0, 0, 0, 0 (for rbga)
- Then add AR Camera Background and AR Camera Manager
- Build and test the scene

## lab8: Setting up locomotion

The XR Interaction Toolkit provides a set of components for locomotion. Locomotion refers to the way users move around or navigate within a virtual environment (the XR experience).

The main components of locomotion are:

**Locomotion System**: This controls how the XR Origin (representing the user) can move or navigate in the virtual scene. It relies on XR Origin

**Continuous Dynamic Move Provider:** It lets the user smoothly move through the virtual environment over time.

**Continuous Turn Provider (replaced with Dynamic Move Provider in Unity 6)**: It allows the user to smoothly rotate over time, providing a more gradual and fluid turning motion.

**Snap Turn Provider**: It enables the user to rotate in fixed angles, providing a quick and _discrete_ way to change their orientation in the virtual world.

**Grab Move Provider**: It allows the user to move in the virtual space in a way that responds to the movement of their controllers.

**Two-Hand Grab Move Provider**: This is similar to Grab Move, but it involves using both hands to not only move but also rotate and scale the user's position in response to the controller movements.

Let us configure locomotion:

- Add an empty gameObject inside the XR Environment, call it Ground
- Inside the Ground, add a Cube gameObject
- Change the Transform of the Cube to make it as a ground platform
- If you wanted change the color of the ground by creating a material
- Add an empty gameObject called XR Locomotion
- Reset Transform of the XR Locomotion
- Add the component Locomotion Mediator to the XR Locomotion
- Add the component XR Body Transformer to the XR Locomotion
- Inside XR Locomotion, add the prefabs, Turn and Move
- Build and test the scene

## lab9: Setting up teleportation

The XR Interaction Toolkit provides a set of components for teleportation. Teleportation is a way of navigation where the user jumps from one place to another in the virtual world.

There are two main components to enable teleportation:

**Teleportation Provider**: Allows the user to move instantly from one place to another within the XR environment as if they are teleporting. It relies on the **Locomotion System**.

**Teleportation Area**: This is an interactable. It enables teleportation for a GameObject.

Let us configure teleportation:

- Add Teleportation prefab to the XR Locomotion
- Add the component Teleportation Provider to the Teleportation gameObject
- Inspect Teleportation and drag and drop the component XR Locomotion into the slot Mediator
- Add component teleportation area to the ground cube and set interaction layer mask to teleport
- Build and test the scene

## lab10: Setting up grab interaction

Let us set up the grab interaction to the dolphin gameObject:

- Add the dolphin to the scene if is not already in the scene
- Attach the Rigidbody component to dolphin gameObject
- Attach the BoxCollider component to dolphin gameObject
- Adjust the BoxCollider around the dolphin gameObject
- Attach the XR Grab Interactable component to dolphin gameObject
- Build and test the scene

## lab11: Setting up affordances

Affordance is the type of feedback the user receives when interacting with objects in the scene. This could be color or audio (There is also an automatic haptic in Meta Quest).

Let us add two affordances: color and audio to the dolphin

- Add a gameObject to the dolphin gameObject, call it “Interaction Affordance”
- Attach the script component “XR Interactable Affordance State Provider” to the Interaction Affordance
- Uncheck Ignore Focus Events in the script properties
- Add a gameObject to the Interaction Affordance gameObject, call it “Color Affordance”
- Add a grameObject to the Interaction Affordance gameObject, call it “Audio Affordance”
- Attach Color Material Property Affordance Receiver to the Color Affordance (This will automatically add Material Property Block Helper component)
- Inspect Color Affordance, and drag and drop the Dolphin_Body into the slot ‘Renderer’ of Material Property Block Helper
- Inspect Color Affordance, and drag and drop the Interaction Affordance gameObject into the slot of ‘Affordance State Provider’ of Color Material Property Affordance Receiver
- Click on the donut of Affordance Theme Datum of Color Material Property Affordance Receiver and search for ColorAffordanceTheme
- Inspect Color Affordance and check the box labeled **Replace Idle State Value With Initial Value** to ensure the original color of the material is used when the state returns to idle.
- Attach Audio Affordance Receiver to the Audio Affordance gameObject
- Drag and drop the Interaction Affordance gameObject into the slot of ‘Affordance State Provider’ of Audio Affordance Receiver
- Click on the donut of Affordance Theme Datum of Audio Affordance Receiver and search for AudioAffordanceTheme
- Build and test the scene

Learn more:

- [:u[https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/affordance-system.html]](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/affordance-system.html)

## lab11: Setting up a wheel

- Do the same as in Unit 3 to add the wheel prefab
- Analyze the script **XRKnob** attached to the wheel prefab
- In particular, the function **onValueChange**.

## lab12: Setting up a climb

- Create a gameObject called Climb

- Search for the prefab Ladder and add it to the Climb gameObject

- Import the asset Climbing Wall using the link below

  - [:u[https://drive.google.com/file/d/1PH9V-VD41P6b_nOZTfzXrU8XFUTnHfVC/view?usp=drive_link]](https://drive.google.com/file/d/1PH9V-VD41P6b_nOZTfzXrU8XFUTnHfVC/view?usp=drive_link)

- Search for the prefab Climbing Wall among the assets and add it under the Climb gameObject

- Notice that the handles of the ladder have Climb Interatable component

- Notice that the routes of the wall have Climb Interatable component

- Add Climb prefab to the XR Locomotion

Todo

[:u[https://docs.google.com/document/d/1mtyJnhl_9htLskLBJkOG2q796429YDnedtuKBWI_PLk/edit?usp=sharing]](https://docs.google.com/document/d/1mtyJnhl_9htLskLBJkOG2q796429YDnedtuKBWI_PLk/edit?usp=sharing)

# XR Design Space

Navigation

- teleportation

- locomotion

  - snap
  - smooth

Interaction

- point and commit
- hands-free

Modality

- Video
- Audio
- Text
- UI components (button)
- 3D objects
- Environment
- Skybox
- Terrain

Sensing

- Camera
- Depth
- Mice
- tracking (image, eye, body, env)

3D Processing and rendering

- Scene understanding

  - Plane detection
  - …

- Spatial mapping

- Coordinate system

- Spatial anchors

- 3D rendering

- Raycasting

Affordance / feedback

- Hover
- Select
- Activate
- Color
- Sound
- Haptic

# lab1 - Initial XR Project Setup

## Unit 1: Creating a Unity URP Project: You can call it MyAirPlaneGameStarter

1.  Create a new project using Unity Hub
2.  Select URP 3D (Universal Render Pipeline) and click create
3.  Change the build settings  (File | BuildSettings) to Android and click “Switch Platform”

In Unity, developers can customize how the graphics system renders its frames. URP is a pipeline created on the top Scriptable Render Pipelines. The Scriptable Render Pipeline (SRP) system gives developers fine-grained control over what rendering features the engine should and should not enable, which allows them to meet very specific performance and visual quality for a project.

## Unit 2: Organizing a Project

1.  Create a folder named URP-examples inside the **Assets** folder
2.  Drag and drop the example folders into the URP-examples (Scenes, TutorialInfo, and the Readme file)
3.  Create an Assets folder named \_App
4.  Inside the folder **\_App/**, create these folders: Materials, Prefabs, Scenes, and Scripts

## Unit 3: Installing XR Plugin

1.  Open the Project Settings window by selecting( Edit | Project Settings)
2.  In the Settings menu on the left, select XR Plugin Management
3.  Click the Install **XR Plugin Management** button
4.  Check the checkbox for the AR plugin you want to use. For example, for Android, select **ARCore** (for iOS, it would be ARKit)
5.  Click “Yes“ if asked “_Do you want to enable the backends? Doing so will RESTART the editor._”
6.  Select XR Plug-in Manager
7.  Select Project Validation
8.  Potential errors will appear in **red**. If so, click the “Fix all” button (on the top right of the popup window)

## Unit 4: Installing AR Foundation

1.  Open Package Manager (Window | Package Manager)
2.  Set the package filter in the top left to Unity Registry to see a list of all the official packages
3.  In the search box, type “ar”. You should now see all the AR-related packages in the list
4.  Select **AR Foundation**, and then press Install (if not installed)

Unit 5: Check (or configure) Input Handler

1.  Open Package Manager
2.  Select Registry
3.  Find Input System (use the search field and type in input), and click Install (if not installed)
4.  Open the Player Settings window by going to Edit | Project Settings | Player
5.  Find **Other Settings** | **Configuration** | **Active Input Handling** and select Both (if not already in both)

## Unit 5: Adding AR Camera Support to Universal Render Pipeline (URP)

1.  In the Project window, locate the folder that contains the URP renderer files. This is usually the _Assets/Settings/_ folder
2.  In the **step 1 folder,** select each file that ends with **-Renderer**
3.  In the inspector window: “Add Renderer Feature” component and “AR Background Renderer Feature”

## Unit 6: Make sure that you have mobile development (Android/ARCore)

1.  Build support modules: make sure you have installed the Android platform
2.  Target Platform: make sure your build platform is android
3.  XR Plugin: make sure the ARCore plugin is installed, Edit | Project Settings, then select XR Plug-in Management
4.  USB Debugging: make sure you enable debug mode on your mobile device

## Unit 7: Check Android Player settings

1.  Other Settings | Minimum API Level, select Android 7.0 (API Level 24) or higher (PS. this should be handled with “Unit 4 | step 9”)

## Unit 8: Install ARCore Extensions

1.  Download the latest arcore-unity-extensions-_.tgz tarball from the GitHub releases page at _[_https://github.com/google-ar/arcore-unity-extensions/releases/_](https://github.com/google-ar/arcore-unity-extensions/releases/)_ (arcore-unity-extensions-_.tgz)
2.  Open the Package Manager using Window | Package Manager
3.  Click the add button and select Add package from a tarball
4.  Locate the file you downloaded from GitHub (arcore-unity-extensions-\*.tgz tarball)
5.  Click Open

## Unit 9: Building a test scene

1.  In the Project window, open \_App/Scenes (double click)
2.  Right-click to create a new scene named **BasicTest**
3.  Double-click on **BasicTest** to open it in the Hierarchy window
4.  In the Hierarchy window, delete the default Main Camera
5.  Add an AR Session object by selecting GameObject | XR | AR Session
6.  Add an XR Origin object by selecting GameObject | XR | XR Origin
7.  Add a point cloud manager to the XR Origin object by clicking **Add Component** in the Inspector window. Then, enter “ar point” in the search field and select **AR Point Cloud Manager** (this detects **feature Points**: These are distinct points in the physical environment that the AR system can recognize and track. They are typically points with high contrast or distinct texture, making them easier to identify from different angles.)
8.  Notice that the Point Cloud Manager has an empty slot for a “Point Cloud Prefab”
9.  Create a Particle System by selecting GameObject | Effects | Particle System
10. In the Inspector window, rename it PointParticle
11. On the Particle System component, uncheck the Looping checkbox
12. Set its “Start Size” to 0.1
13. Uncheck the Play on Awake checkbox
14. Click Add Component, enter “ar point” in the search field, and select **AR Point Cloud**
15. Click Add Component and select AR **Point Cloud Particle Visualizer**
16. Drag and drop the PointParticle object from the Hierarchy window to the Prefabs folder in the Project window (we created \_App/Prefabs before). This makes the GameObject into a prefab
17. Delete the PointParticle object from the **Hierarchy** window
18. In the Hierarchy window, select the AR Session Origin object
19. From the Project window, drag the PointParticle prefab into the AR Point Cloud Manager | Point Cloud Prefab slot
20. Save the scene using File | Save
21. Open the Build Settings window using File | Build Settings
22. Click the Add Open Scenes button to add this scene to the build list
23. In the Scenes in Build list, uncheck all scenes except the BasicTest one
24. Ensure your device is connected to your computer via USB cable
25. Press the Build And Run button to build the project and install it on your device. It will prompt you for a save location

# lab2 - Discover AR Foundation Samples

## Unit 1: Explore AR Foundation

1.  Dowload [ ](<https://github.com/Unity-Technologies/arfoundation-samples/tree/5.1)%C2%A0>)<https://github.com/Unity-Technologies/arfoundation-samples/tree/5.0>
2.  Add the project to unity hub
3.  Open the project project using the editor
4.  Open the SimpleAR
5.  Find two GameObjects of particular interest: AR Session and AR Session Origin
6.  Select the AR Session Origin object and examine its components in the Inspector window. These include AR Plane Manager, AR Point Cloud Manager, AR Raycast Manager, and a Place On Plane
7.  Build And Run the project in your mobile device

## Unit 2: Export AR Foundation Samples as a Package for Reuse in other projects

1.  In project window, create a new folder under Assets named ARF-samples
2.  Drag and drop the following folders into the ARF-samples one: Materials, Meshes, Fonts, Prefabs, Scenes, Scripts, Shaders, and Textures. That is, move all of them but leave the XR and XRI folders at the root
3.  Right-click on the ARF-samples folder and select Export Package
4.  The Exporting Package window will open. Click Export
5.  Choose a directory outside this project's root, name the file (for example, arf-samples), and click Save

# lab3 - Initial XR Scene

## Unit 1: Importing AR Foundation in a new AR Project

1.  Locate the folder of your project: NameOfYourGameStarter

2.  Create a copy of your project (just to keep your initial project clean, in case you want to start again)

3.  Add and open your your project in Unity Hub

4.  Import the package from the main menu by selecting Assets | Import Package | Custom Package

5.  Locate the arf-samples.unitypackage file on your system and click Open

6.  The Import Unity Package window will open. Click Import

7.  Then, go to Player Settings using Edit | Project Settings | Player, select Configuration | Active Input Handling, and choose Both, … click Apply

8.  Check the console you will see errors. Let’s fix them.

9.  Install com.unity.xr.interaction.toolkit (Window | Package Manager | “+” | … by name)

10. Assets/Scenes/ARKit/ARCollaborationData/AnchorInfoManager.cs(52,23): error CS0227: Unsafe code may only appear if compiling with /unsafe. Enable "Allow 'unsafe' code" in Player Settings to fix this error.

    1.  Open Edit | Project Settings
    2.  Select tab Player
    3.  Find “Script compilation”; then, check “allow unsafe code”

11. Now you should not have any errors in the console

## Unit 2: Running an AR Scene

1.  Open the SimpleAR scene from the Project window by navigating to the ARF-samples/Scenes/SimpleAR/ folder and double-clicking the SimpleAR scene file
2.  Open the Build Settings window by going to File | Build Settings
3.  For the Scenes in Build list, click the Add Open Scenes button and uncheck all the scenes in the list other than the SimpleAR one
4.  Ensure your device is connected via USB
5.  Build And Run

## Unit 3: Create a new sample scene

1.  Create a new scene by going to File | New Scene

2.  If prompted, choose the Basic (Built-in) template. Then, click Create

3.  Delete Main Camera from the Hierarchy

4.  Add an AR Session by selecting GameObject from the main menu, then XR | AR Session

5.  Add an XR Origin by selecting GameObject from the main menu, then XR | XR Origin

6.  Unfold XR Origin and select its child; that is, Main Camera. In the Inspector window, use the Tag selector at the top left to set it as our MainCamera. (This is not required but it is a good practice to have one camera in the scene tagged as MainCamera

7.  Save the scene using File | Save As, navigate to the Assets/Scenes/ folder, name it BasicARScene, and click Save

8.  Explore / Inspect / Check the documentation of the following objects:

    1.  XR Session
    2.  XR Origin
    3.  Camera

XR/AR Session: Manager of XR session. It enables or disables XR on the target device.

XR Origin: Manager of objects and tracking features in the scene, it processes, computes, and updates objects’ position, orientation, and scale.

Camera: Player’s viewport in a scene.

## Unit 4 Adding a AR Plane detection

1.  Select the XR Origin object from the Hierarchy window
2.  Add a Point Cloud Manager by selecting Add Component, searching for ar in the search input field, then clicking AR Point Cloud Manager
3.  Add a Plane Manager by selecting Add Component, searching for ar in the search input field, and clicking AR Plane Manager
4.  On the AR Plane Manager, change Detection Mode to only horizontal planes by selecting Nothing (to clear the list), then selecting Horizontal
5.  In the Inspector window, go to AR Point Cloud Manager | Point Cloud Prefab and press the doughnut icon on the right-hand side of the field to open the Select GameObject dialog box
6.  Click the Assets tab and double-click the AR Point Cloud Visualizer prefab
7.  Likewise (do the same as for list item 6.), for AR Plane Manager | Plane Prefab, press the doughnut icon on the right-hand side of the field to open the Select GameObject dialog box
8.  Click the Assets tab and double-click AR Feathered Plane
9.  Save the scene by going to File | Save

## Unit 5: Adding AR Raycast Manager

1.  Select the XR Origin object from the Hierarchy window
2.  Select Add Component | search for ar in the search input field, and click AR Raycast Manager

AR Raycast Managers belong to Unity AR Foundation’s Trackable Managers.

In AR Foundation, "trackables" are all features that we can detect and track in the real world.

Trackable features include planes, point clouds, anchors, environment probes, faces, images, and 3D objects.

AR Raycast Managers is a component script, that will process and update a raycast automatically. Raycast will then be used to detect planes.

## Unit 6: Adding Light Estimation

1.  In the Hierarchy window, select the Directional Light object
2.  In the Inspector, click Add Component, search for light estimation, and add the Basic Light Estimation component
3.  In the Hierarchy window, find AR Camera (child of XR Origin), drag it into the Inspector window, and drop it onto the Light Estimation | Camera Manager slot
4.  In the Hierarchy window, select AR Camera, then set AR Camera Manager | Light Estimation to Everything. Note that not all platforms support all light estimation capabilities, but using the Everything flags will have them use all of the ones that are available at runtime
5.  Save your work by going to File | Save

In XR (AR/MR) the user environment has already a real light. Light estimation is a technique for capturing, replicating, and integrating the user environment's light in Unity XR.

As the user moves through their environment, their device will take pictures and build an internal representation of the lighting, which is then injected into Unity's lighting system for use with materials and shaders.

## Unit 7: Building and running the scene

1.  Open the Build Settings window by going to File | Build Settings
2.  For the Scenes in Build list, click the Add Open Scenes button and uncheck all the scenes in the list other than this current scene (mine is named BasicARScene)
3.  Ensure your device is connected to your computer via USB
4.  Press the Build And Run button to build the project and install it on your device. It will prompt you for a location; I like to create a folder in my project root named Builds/. Give it a filename (if required) and press Save. It may take a while to complete this task”

# lab1 - XR AIRPlane Setup

This is a project created using the URP template and integrates AR Foundation.

## Unit 1: Clone and open the project

1.  Clone the project: [Todo]
2.  Add the project to your Unity hub
3.  Open the project in Unity

## Unit 2: Set up

1.  Make sure that the build support for mobile is all setup

    1.  Android platform
    2.  Target Platform: make sure your build platform is android
    3.  XR Plugin: make sure the ARCore plugin is installed, Edit | Project Settings, then select XR Plug-in Management (check project validation for errors)
    4.  USB Debugging: make sure you enable debug mode on your mobile device

2.  Build and deploy the project

## Unit 3: Explore Plane Prefabs

1.  Create and open a new scene called PrefabsScene
2.  Add the prefab PathRainbowPlane to the scene
3.  Explore the scene in the editor, the prefab in the hierarchy, and the associated components in the Inspector
4.  Play the scene, you should see a Plane following a path.
5.  Notice that the engine of the Plane is not running (the propeller is not spinning)
6.  Inspect the Plane Prefab using Hierarchy and Inspector windows. Identify the script that manages the engine and activate it
7.  Add the other Path Plane prefabs to the scene
8.  Activate their engine if it is not done already
9.  You can activate or deactivate prefabs in a scene to explore them one by one (select a gameObject then in the Inspector click on the checkbox next to the name of the gameObject).

## Unit 4: Explore Missile Prefab

1.  Deactivate the three-plane prefabs
2.  Add Missile Prefab to the scene
3.  Explore the scene in the editor, the prefab in the hierarchy, and the associated components in the Inspector
4.  Notice that the missile is not rotating as seen in the demo
5.  Inspect the Missile Prefab using Hierarchy and Inspector windows. Identify the script that manages the Missile
6.  Explore the script. There are four main functions: IdleRotate, FollowTarget, CheckForTarget, and Shoot
7.  Can you make the Missile rotate

## Unit 5: Explore Bullet Prefab

1.  Do the same as Unit 3 to explore Bullet Prefab

# lab2 - XR Spawn Missile and AirPlanes at Runtime

## Unit 1: Creating a scene

Create a scene that detects horizontal planes

Add the script PlaceObjectsOnPlane to XR Origin

Explore the script PlaceObjectsOnPlane in the Inspector and your code editor

Add the script DisableTrackedVisuals to XR Origin

Explore the script DisableTrackedVisuals in the Inspector and your code editor

## Unit 2: Placing objects on the plane

Our application can detect horizontal planes. That’s interesting but not that much useful.

Let us add the missile game object on the plane when the user taps it through the device.

Select XR origin and add script “Place Objects on Plane”

Notice the different attributes of the script “Place Objects on Plane”

One of the attributes is Spawner which is of type gameObject.

→ Right-Click on the scene’s name and add a gameObject called **Spawner** (select gameObject | Create Empty …)

→ Drag and drop this **Spawner** into its slot in “XR Origin | Place Objects on Plane”

Another one is ShootPlane, also of type gameObject.

→ Right-Click on the scene name and add a gameObject called **ShootPlane**

→ Drag and drop this **ShootPlane** into its slot in “XR Origin | Place Objects on Plane”

A third one is “Placed Prefab”, this will be the object that we will place on the plane.

→ Click on the donut next to the slot of the attribute, select assets from the popup tab, and search for the prefab “**missile variant**”, then double-click on it in the result search list to add it to the slot.

Another attribute is “Can reposition”

→ Uncheck this attribute if you want the object to state still in its original place after the first tap.

## Unit 3: Creating a spawner script

Create a script called Spawner inside the folder \_App/Scripts

Remove Start and Update callbacks

Add a static `Instance` property to make the script singleton

```js
public static Spawner Instance { get; private set; }
```

Add Awake callback function

Change the Awake callback function to assign `this` to `Instance (Instance = this;)` if it’s null otherwise destroy this (`Destroy(this);`).

Add the script to the gameObject **Spawner** (select Spawner in the Hierarchy window then click on Add Component and search for the script Spawner OR drag and drop the script as a component into the Inspector window of the gameObject).

## Unit 4: Building and testing the app

Build and deploy the app.

You should be able to

- detect horizontal planes.
- tap to add a missile object on the plane

The missile should rotate (randomly in place) when there is no target in the sky.

Double-click the prefab “missile variant” to open it in the Hierarchy window

Check the script “Turret AI” component.

Double-click on the script slot to open your code editor

Scan this script to locate the parts responsible for handling the object rotation

Add the missing code so that the missile rotate

You can build a test again to see the missile rotating

## Unit 5: Adding a plane prefab to the scene

In the **Spawner** script file, create a public property of type GameObject: redPlane

The object redPlane will be added to the scene at runtime at the same time as the missile object.

Select the gameObject Spawner in the Hierarchy window,

→ You should be able to see “Red Plane” property in the Inspector window

→ Click on \_App/Prefabs folder and drag and drop PathRedPlane into the slot of “Red Plane” property

We want to instantiate Red Plane at runtime but:

> The question is how we determine the position of the redPlane? Where can we place it in 3D space? We need XYZ coordinates.

For this, we can use the position of the missile as a reference and we place the plane at a specific position on the top of the missile.

So let’s create a variable (property) to store the missile position.

### Unit 4.1: Storing the missile position in Spawner

Create a private property called `missilePosition` of type `Vector3`. This will be the position of the missile on the plane

Create a public function called `setMissilePosition` it takes `Vector3 pose` as a parameter

```js
public void setMissilePosition(....)
{
  // ....
}
```

We make it public so that other scripts can access it.

Other scripts can call public functions.

### Unit 5.1: Setting the missile position

Remember the Script “Place Objects One Plane”. When the user taps on the screen, we get the position of the hit (using raycast) and we instantiate the missile at the hit position.

Open the script: explore once again this script. Locate when we get **_hitPose_** to instantiate **PlacedPrefab**.

Then, call `setMissilePosition`

```js
Spawner.Instance.setMissilePosition(hitPose.position);
```

### Unit 5.3: Spawning plane

Now we have the position of the missile set up. We can now create a function that instantiates a plane. This function will take a plane game object and instantiate it on the top of the missile.

Here is a function with some missing parts that you should complete:

```js
public void spawnPlane(GameObject plane)
{
// empty object to work with the transfrom
GameObject planeSpawnPoint = ??


// random height for the plane
// assign a random value between (range) 0.5f, 1.5f
float extraHeight = ??


// random depth for the plane's Z axis
// same, assign a random value between .5f, 1.5f
float extraDepth = ??

// plane position
Vector3 planeSpawnPosition = new Vector3(.0f, this.missilePosition.y + extraHeight, this.missilePosition.z + extraDepth);

// set the position of the spawn
planeSpawnPoint.transform.position = ??;

// instanciate a plane at the spawn position
Instantiate(plane, planeSpawnPoint.transform);

}
```

Add a function `spawnRedPlane` that uses `spawnPlane:`

```js
public void spawnRedPlane()
{
  spawnPlane(redPlane);
}
```

### Unit 4.4: Instantiating RedPlane

Ok. Now, we can call spawnRedPlane to instantiate RedPlane when we add the missile object to the scene.

Open the script: explore once again this script. Locate when we get **_hitPose_** to instantiate **PlacedPrefab**.

Call the function spawnRedPlane

```js
Spawner.Instance.spawnRedPlane();
```

### Unit 4.5: Building and testing the app

Build and deploy the app.

You should be able to

- detect horizontal planes.
- tap to add a rotating missile object on the plane
- see the red airplane following a path

This is great, but the missile is rotating randomly. It should follow its targets airplanes (for now we have only the red one).

Double-click on the prefab “missile variant” and open the script “Turret AI” associated with it.

Check the function `FollowTarget`

Check the `Update` callback of the script

In the Update callback, we have the condition of currentTarget, we should call `FollowTarget` if the currentTarget is not null:

```js
if (currentTarget != null)
{
// Todo
// call follow target here
```

Now the missile object should follow the target redPlane.

You can build a test again to see the missile rotating.

## Unit 6: Spawning greenPlane and rainbowPlane prefabs

Repeat the same step as for redPlane to instantiate `greenPlane` and `rainbowPlane` prefabs in the scene

## Unit 7: Building and testing the app

Build and deploy the app to see if everything is working as expected.

# lab3 - XR Shoot AirPlanes

## Unit 1: Shooting AirPlanes

In the previous module, we created a gameObject ShooPlane which is part of the missile variant prefab. It’s time to create a script for this gamaObject.

### Unit 1.1: Create a shooting script

In the folder \_App/Scripts create a script called **Shoot**

Add a public property missile to the script

```js
public GameObject missile;
```

### Unit 1.2: Adding shooting logic when the user touches the screen

Will use some Unity APIs

Input: an API to work with the user’s input, touch, keyboard, etc.

Here is an indented algorithm that we should implement (in Unity terms):

1.  Check if there is any touch interaction: Input.touchCount > 0, then

    1.  Get the first touch: Touch touch = Input.GetTouch(0);

    2.  Check if a touch has begun: touch.phase == TouchPhase.Began, then

        1.  Create a raycast to get the collision point between the user's touch and a game object: RaycastHit hit;

        2.  Create a ray from camera to the touch point: Ray ray = Camera.main.ScreenPointToRay(touch.position);

        3.  Create a variable to store hit on touch: bool hitOnTouch = Physics.Raycast(ray, out hit);

        4.  Check if hit on touch is true: hitOnTouch, then

            1.  log what was hit: Debug.Log("Touch on hit: " + [hit.transform.name](http://hit.transform.name));
            2.  Assign the touched gameObject to the currentTarget of the missile’s TurretAI script: missile.GetComponent\<TurretAI>().currentTarget = hit.transform.gameObject;
            3.  Call shoot function: missile.GetComponent\<TurretAI>().Shoot(hit.transform.gameObject);

        5.  Otherwise, log: Debug.Log("Nothing was hit");

Implement this algorithm in the Update method.

## Unit 2: Building and deploying the app

Build and deploy the app.

You should be able to:

- detect horizontal planes
- tap to add a rotating missile object on the plane
- see the airplanes following their paths
- touch a plane to shoot it

The plane does not explode

## Unit 3: Adding collision effects

The prefab “Bullet_Missle Variant” has

- the projectile script, and
- capsule collider

The collider will a callback OnTriggerEnter when there is a collision with other objects

Check the projectile script

Locate the callback OnTriggerEnter

Notice the condition that checks if the bullet collided with RedPlane

```js
if (other.transform.tag == "RedPlane")
```

If so, destroy the collided object (which is the “other”) then call the Explosion function

```js
Destroy(other.transform.gameObject);
Explosion();
```

## Unit 4: Building and deploying the app

Build and deploy the app.

What do you notice?

RedPlane is destroyed when we shoot it.

Other planes are not destroyed.

Check the Projectile script

Locate the callback OnTriggerEnter

Complete the following conditions, to consider other types of planes

```js
if (other.transform.tag == "RedPlane")
```

Build, deploy, and test the app.

Notice that when a plane is destroyed it is not re-created again. Let’s do that.

## Unit 5: Spawning new AirPlane after shooting it

Open the Spawner script.

Create a function

```js
public void spawnRedPlaneAfterTime(float time)
{
  Invoke("spawnRedPlane", time);
}
```

Open Projectile script

Inside the condition of OnTriggerEnter callback

Add anther condition if other.transform.tag, then == “RedPlane”, then

Call Spawner.Instance.spawnRedPlaneAfterTime(2.0f);

Do the same work to spawn other planes.

## Unit 6: Building and testing

Build, deploy, and test the app.

## Unit 7: Adding a debugging script LogToScreen

Analyze the following script to understand it:

```js
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class LogToScreen : MonoBehaviour
{
	uint qsize = 15;
	Queue logQueue = new Queue();


	// Start is called before the first frame update
	void Start()
	{
		Debug.Log("start logging...");
	}

	void OnEnable()
	{
		Application.logMessageReceived += HandelLog;

	}

	void OnDisable()
	{
		Application.logMessageReceived -= HandelLog;
	}

	void HandelLog(string logString, string stackTrace, LogType type)
	{
		logQueue.Enqueue("" + type + ": " + logString);

		if (type == LogType.Exception) {
			logQueue.Enqueue(stackTrace);
			while (logQueue.Count > qsize) {
				logQueue.Dequeue();
			}
		}

	}

	void OnGUI()
	{
		GUILayout.BeginArea(new Rect(Screen.width - 400, 0, 400, Screen.height));
		GUILayout.Label("\n" + string.Join("\n", logQueue.ToArray()));
		GUILayout.EndArea();
	}
}
```

Create an empty game object and add LogToScreen to the scene

Attach the debug script to the gameObject LogToScreen

## Unit 8: Building and testing

Build, deploy, and test the app.

# lab 1 - Hello XR Mini Aquarium

## Unit 1: URP Project

Create a URP 3D project

Switch project to Android

(File | Build Settings)

## Unit 2: Install plugins

1.  Install: XR Plug-in Management
    (Edit | Package Settings)

2.  Install the following plugins by name (Window | Project Manager)

    1.  com.unity.xr.interaction.toolkit
    2.  com.unity.xr.arfoundation
    3.  com.unity.xr.hands
    4.  com.unity.xr.openxr
    5.  com.unity.xr.meta-openxr
    6.  com.unity.settings-manager

3.  Check the validation and fix the issues

## Unit 3: Assets import

Download the assets in this drive:

<https://drive.google.com/drive/folders/1lNumr2i_Ssn7bvHhSIDJeBiCu6562RIC?usp=sharing>

- MR_Setup
- XRI_Examples
- Mini_Aqua

Important the assets in your project

## Unit 4: XR setup

Create a scene: MiniAquariumScene

## Unit 5: URP setup

1.  Locate the folder “Project Configuration” inside Assets/settings

2.  Locate the file “SampleSceneProfile” inside Assets/settings

3.  Delete files inside Assets/settings **EXCEPT** for “_Project Configuration_” and“_SampleSceneProfile_”

4.  Update the Graphics (Edit | Project Settings), choose “Standalone Performant Preset”

    ![{width=636,height=auto}](attachments/urp-graphics-cfg.png)

5.  Search and the prefab MRInteractionSetup to the scene

6.  Inspect the Camera and change the Renderer in the Rendering, choose Default Renderer (Performant URP Renderer config)

    ![{width=496,height=auto}](attachments/urp-graphics-camera-cfg.png)

## Unit 6: Add environment

1.  Add an empty GameObject called: Env
2.  Reset the the transform of the Env
3.  Search for the prefab Environment, and add it to GameObject Env

## Unit 7: Mini Aquarium setup

1.  Search and add the prefab “Aquarium” to the scene
2.  Position the Aquarium in the scene
3.  Search and add the prefab “SeaTurtle” and add it the scene
4.  Position the SeaTurtle inside the Aquarium

## Unit 8: Build and test

Build and test the project

# lab2 - Unity XR Aquarium Interactors

The XR Unity interaction Toolkit handles user interactions. It supports both:

- Motion controllers
- Hands

These interaction states always involve three aspects:

- [Interactable](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/architecture.html#interactables) Providers: Objects in a scene we can hover, select, focus, and/or activate. This interaction is enabled using Interactors.
- [Interactor](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/architecture.html#interactors) Providers: Components that handle the actions of hovering and selecting Interactable objects in the world.
- [Affordance](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/affordance-system.html) Providers: Components that provide feedback to users when interacting with objects, this could be: color, audio, haptic, or transformation.

## Interaction States

| State        | Function                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Hover**    | If an Interactable is a valid target for the Interactor its state changes to Hover. Hovering on an object signifies an intention to interact with it, but doesn't typically change the behavior of that object, though it might create a visual indicator for this change of state, like how a hovered button changes tint.                                                                                                                                                                                                                                                    |
| **Select**   | Selection requires an action such as a button or trigger press from the user to enable the Select state. When an Interactable is in the Select state, Unity considers the selecting Interactor to be interacting with it. For example, Selection can simulate picking up a grabbable object, holding a lever, or preparing to push a door that has focus via hovering.                                                                                                                                                                                                         |
| **Focus**    | An Interactable is focused when it is selected. This focus persists until another Interactable is selected or the Interactable explicitly attempts to select nothing. This state is useful for performing actions on an object. For example - gaining focus of an object and then manipulating its color in a menu.                                                                                                                                                                                                                                                            |
| **Activate** | Activation is an extra action, typically mapped to a button or trigger that affects the currently selected object. This lets the user further interact with an object they've selected. The Activate action depends on the Interactable. For example, you can use Activate to toggle a grabbable flashlight on/off or shoot a ball launcher. You can hook the component to process Activate into an action without any additional code by hooking an existing callback using the Inspector window under **Interactable Events** and then add to **Activated** via UnityEvents. |

> — source: <https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/index.html>

## Unit 1: Add a simple interaction

### XR Simlple Interactable

This is the component to handle simple interaction: hover, select, focus, and activate.

![{width=376,height=auto}](attachments/xr-simple-interaction.png)— XR Simple Interactable

1.  Inspect the from the Mini Aquarium
2.  Add XR Simlple Interactable to your Dolphin

Explore the hover, select, and grab (using grip or pinch)

## XR Grab Interactable

This is the component that handles Grab interactions using one-hand (or controller).

It also handles simple interaction, such as hover, select, focus, and activate.

It requires a RigidBody component.

![{width=401,height=auto}](attachments/xr-grab-interaction.png)— XR Grab Interactable

# lab 3 - Unity XR Locomotion

The XR Interaction Toolkit provides a set of components for locomotion.

Locomotion refers to the way users move around or navigate within a virtual environment (the XR experience).

The main components of locomotion are:

**Locomotion System**: This controls how the XR Origin (representing the user) can move or navigate in the virtual scene. It relies on XR Origin

**Continuous Dynamic Move Provider:** It lets the user smoothly move through the virtual environment over time.

**Continuous Turn Provider (replaced with Dynamic Move Provider in Unity 6)**: It allows the user to smoothly rotate over time, providing a more gradual and fluid turning motion.

**Snap Turn Provider**: It enables the user to rotate in fixed angles, providing a quick and _discrete_ way to change their orientation in the virtual world.

**Grab Move Provider**: It allows the user to move in the virtual space in a way that responds to the movement of their controllers.

**Two-Hand Grab Move Provider**: This is similar to Grab Move, but it involves using both hands to not only move but also rotate and scale the user's position in response to the controller movements.

# lab4 - Unity XR Teleportation

The XR Interaction Toolkit provides a set of components for teleportation

Teleportation is a way of navigation where the user jumps from one place to another in the virtual world.

There are two main components to enable teleportation:

**Teleportation Provider**: Allows the user to move instantly from one place to another within the XR environment as if they are teleporting. It relies on the **Locomotion System**.

**Teleportation Area**: This is an interactable. It enables teleportation for a GameObject.

# XR UX and prototyping - Aquarium

MS

<https://youtu.be/D5TfbdSbVHg?t=808>

# lab - Unity More Interactors

Learn more

# Unity XR Concepts - Part 2

# lab - Unity XR Garden Interactors

![{width=281,height=auto}](attachments/xr-garden.png)

Add a GameObject Garden to the scene.

Reset the transform of the Garden GameObject

Add a cube to the station. The cube will be the table of the Watering Can.

## Watering Can

1.  Add the prefab WateringCan.
2.  Position the WateringCan on the top of table (cube).
3.  Analayze the script **onTilt**, OnVelocity, and **RayAttachModifier** attached to the wheel Watering Can
4.  PlantGrows

## Plant

Ajouter the PlantGrows to the Garden GameObject.

# lab - Unity XR Hand Menu

## Unit 1: Hand menu

1.  Add an empty GameObject called: **UI Hand Menu**

2.  Reset the transformation of the GameObject

3.  Search for the prefab “_Hand Menu Setup With ScrollView Variant_” and add it to the GameObject: UI Hand Menu

4.  Expand the added prefab to locate the GameObject “Content” (Follow GameObject > Hand Scroll View > Scroll View > Viewport)

5.  Search for the prefab “ListItemBooleanToggle” and add it to the “Content” GameObject

6.  Expland ListItemBooleanToggle

7.  Inspect the Label and change its Text Input to “See through”

8.  Locate Boolean Toggle and change its On Value Changed (see image below)

9.  Analyze the Prefab “Environment”, in particular, the script **FadeMaterial** ![{width=338,height=auto}](attachments/xr-hand-menu-toggle.png)

10. Inspect the Goal Manager and update

    - Fade Materials
    - Passthrough Toggle

    ![{width=411,height=auto}](attachments/xr-goal-manager.png)

## Unit 2: Build and test

1.  Build and test the scene, you should be able to toggle between MR and VR

# lab - Unity XR Station Interactors

![{width=281,height=auto}](attachments/xr-station.png)

Add a GameObject Station to the scene.

Reset the transform of the Station GameObject

Add a cube to the station. The cube will be the base of the station.

## Lever

1.  Add **lever** prefab to the scene (search in assets by “level”).

2.  Make sure that the lever is well scalled and placed on the top of the base (cube).

3.  Analyze the script **XRLever**, attached to Lever, in particular, the function **onLeverActivate**.

4.  Add a Particle System, that

    1.  Releases particles when the **lever is activated**.
    2.  Stops particles when the lever is deactivated.

## Wheel

1.  Do the same to add the wheel prefab
2.  Analayze the script **XRKnob** attached to the wheel prefab
3.  in particular, the function **onValueChange**.

# unity xr template: goal manager

This code is a C# script written for the Unity game engine. It appears to be a part of an augmented reality (AR) onboarding system or tutorial. Let's break down the key components and functionality:

1.  **Goal Struct:**

    - Defines a **`Goal`** struct, representing individual onboarding goals.
    - Each goal has a type from the **`OnboardingGoals`** enum (such as **`Empty`**, **`FindSurfaces`**, or **`TapSurface`**) and a completion status.

2.  **GoalManager Class:**

    - Manages the onboarding goals and their progression.
    - Uses a queue (**`m_OnboardingGoals`**) to store the sequence of onboarding goals.
    - Tracks the current goal, whether all goals are finished, the number of surfaces tapped, and the index of the current goal.
    - Contains a list of **`Step`** objects, each representing a step in the onboarding process with associated UI elements.
    - Exposes various serialized fields for UI elements, toggles, and other components.

3.  **Start Method:**

    - Initializes various variables and components at the start of the script.
    - Enqueues a sequence of onboarding goals into the **`m_OnboardingGoals`** queue.

4.  **OpenModal and CloseModal Methods:**

    - Control the opening and closing of a modal window.

5.  **Update Method:**

    - Called every frame.
    - Calls the **`ProcessGoals`** method if not all goals are finished.
    - In the Unity editor, allows for manually completing the current goal with the space key.

6.  **ProcessGoals Method:**

    - Adjusts the UI and behavior based on the current onboarding goal.

7.  **CompleteGoal Method:**

    - Handles the completion of a goal.
    - Adjusts UI elements and activates/deactivates certain components.
    - Enqueues the next goal if available.

8.  **TurnOnPlanes Coroutine:**

    - Delays for a short time and then enables the ARPlaneManager.

9.  **DisableTooltips Method:**

    - Disables tooltips based on the current goal.

10. **ForceCompleteGoal, ForceEndAllGoals, ResetCoaching Methods:**

    - Methods to force complete goals, end all goals, and reset the coaching process, respectively.

11. **OnObjectSpawned Method:**

    - Event handler for when an object is spawned.
    - Counts the number of surfaces tapped and completes the goal if the required number is reached.

12. **TogglePlayer and TurnOnVideoPlayer Methods:**

    - Control the visibility of a video player.
    - The **`TurnOnVideoPlayer`** method positions and rotates the video player based on the camera's position and orientation.

The script seems to manage a step-by-step onboarding process, guiding the user through different goals in an AR environment, including finding surfaces and tapping on them. It uses various UI elements, toggles, and fades to enhance the user experience. The script also interacts with a video player and includes methods to force complete or reset the onboarding process.

# Introduction To XR Realities

---

# What is AR?

AR technology overlays digital content (texts, graphics, images, videos, audio, 3D objects, etc.) over the user's view of the real environment to see the digital content as part of the real environment. The more the digital content blends with the real world the more engaging the AR content can be.

AR technology is promising in the XR spectrum because of its simplicity. It does not require headsets or goggles.

## Hand-held AR

![{width=400,height=auto}](attachments/IMG_20230309_140431-1-scaled-1-2048x1535.jpg)— Source: <https://mixap-lium.univ-lemans.fr/>

Modern smartphones, tablets, and PCs are equipped with capabilities to handle AR experiences and applications. Millions of users worldwide have one or more of these types of devices. That’s why some of the famous AR applications use hand-held devices.

- Pokemon-go
- Ikea Place
- Snapchat

## Head-worn AR

![{width=503,height=auto}](attachments/With-Microsoft-HoloLens-a-user-connects-the-wires-with-remote-assist-Used-with_W640.jpg)— Source: Helene Xue User Satisfaction in Augmented Reality-Based Training Using Microsoft HoloLens

This type of AR projects digital content into a headset while enabling users to see-through (pass-through).

It is suitable for immersive experiences or where the user needs to perform tasks with their hands. For example, Meta Quest 2 or 3 and Hololens are examples of head-worn AR devices.

## Head-up AR

![{width=512,height=auto}](attachments/Head-up-AR.jpeg)— Source: bing.com

Head-up AR project digital content into the windshield. For example, in automotive or fighter jets the driver or pilot will have information displayed in their view.

# What is MR?

![{width=288,height=auto}](attachments/43fb9b43e5bbe15154b965d91c4b60b1.jpg)— source: <https://www.pinterest.com/>

MR technology blends virtual and real content enabling users to interact with virtual as if they were in the real world. MR is the best of both worlds of AR and VR.

# What is VR?

VR technology creates an isolated virtual world around the user through a headset. The user is immersed in the virtual environment and can explore, navigate, and interact with it.

Unlike AR, VR does not have a see-through or pass-through.

[[/notes/What is AR?]]

# What is XR?

XR is an emerging technology (aka. spatial computing) that:

- Blends physical and digital worlds
- Create multimodal, spatial, and immersive experiences and applications

XR is multimodal because it blends visual, haptic, and auditory interactions that are realistic, as far as possible.

XR is also spatial because most interactions are anchored in physical and virtual spaces and environments.

And finally, XR is immersive because it creates realistic and believable worlds that blur boundaries between the real and the digital world.

As an emerging technology, XR has its toolsets worth learning and mastering.

# XR Interaction

![{width=422,height=auto}](attachments/Screenshot-2023-12-14-at-21.01.41.png)

XR is characterized as human-computer-environment interaction.

- Human understanding: capturing human interactions and input, including, position, hand-tracking, eye-tracking, and speech

<!---->

- Environment understanding: mapping and anchoring of spaces, surfaces, locations, and objects
- Computer processing: sensing, rendering, and keeping track of both human and environment

:::excalidraw{data='[]'}
:::

# XR realities spectrum

![{width=700,height=auto}](attachments/Screenshot-2023-12-14-at-21.06.34.png)

XR is an umbrella term that includes three types of realities: **_augmented reality_** (AR), **_virtual reality_** (VR), and **_mixed reality_** (MR). We often get asked what’s the difference between these three realities. There is a subtle difference between these technologies. However, the field of XR is still developing and boundaries are a bit blurred.

In the following sections, we will define in a bit more detail, each type of reality. But here are some condensed definitions:

- AR: Layers virtual content over a user’s real environment
- VR: Simulates a self-contained virtual environment around the user
- MR: Blends virtual and user’s real environment with interaction between both

:::excalidraw{data='[]'}
:::

# XR Immersion

![{width=540,height=auto}](attachments/NextWaveSTEM.jpg)

— source: [nextwavestem.com](https://nextwavestem.com/stem-resources-news/stem-resources-and-news/artificial-intelligence-for-kids-all-you-need-to-know)

XR is immersive because it creates realistic and believable worlds that blur boundaries between the real and the digital world.

# XR Multimodality

XR is multimodal because it blends visual, haptic, and auditory interactions that are realistic, as far as possible.

## Multimodality

![{width=auto,height=auto}](attachments/Screenshot-2023-12-15-at-15.39.33.png)

Simply put, multimodality is the technique of using multiple “modes” of presenting and communicating information to audiences. For example, instead of using only text (one mode), a multimodal interface would include a combination of text, emojis, images, video, audio, motion, animation, interactivity, or 3D objects, etc.

## Benifit of Multimodality

- Promotes more interactivity
- Presenting information in multiple ways
- Adapts information to befit different audiences
- Supports better comprehension because more senses and cognitive processes are engaged

# XR is Spatial

![{width=391,height=auto}](attachments/spatial-computing.jpeg)— Source: <https://fishermenlabs.com/blog/how-spatial-computing-will-transform-our-world/>

XR is also spatial because most interactions are anchored in physical and virtual spaces and environments.

Spatial computing is a new way of engaging and interacting with the real world. It enables us to see the real world, augment it, and interact with it in new ways.

# XR User Interaction

---

# XR Interaction Toolkit overview

Interactions in a scene are based on two key elements:

- **Interactors**: elements in the scene directly controlled by the user, typically through XR controller hardware, hand tracking, or touch screens on mobile AR devices. Interactors initiate interactions with interactable objects.
- **Interactables**: the objects in a scene that the user can interact with. Interactable objects have states that indicate how they are being interacted with.

Every frame, the active interactors identify which interactable objects they can interact with.

Interactable objects enter the hover state and dispatch hover entered events, which we can use to provide feedback to the user that interaction is possible.

The user can then initiate selection of an interactable, the next phase of an interaction.

# XR Direct Manipulation

![{width=357,height=auto}](attachments/hands-and-controllers-point-and-commit.jpg)

— source: [learn.microsoft.com/en-us/windows/mixed-reality](https://learn.microsoft.com/en-us/windows/mixed-reality)

Direct manipulation is an input model where users use their hands to interact with objects in an XR scene. This is referred to as “near” interaction. This model mimics real-world interactions. For example, a user can poke a button to click it, grab and rotate an object in 3D space, or point and scroll a view.

# XR Gaze-based Interaction

![{width=507,height=auto}](attachments/kma-voice-select-00170.jpg)

— source: [learn.microsoft.com/en-us/windows/mixed-reality](https://learn.microsoft.com/en-us/windows/mixed-reality)

This model is also part of

XR Hand-free model

. This includes eye-gaze and head-gaze interaction.

Eye-gaze enables the use of a user's eyes as an input method for interacting with objects in XR. It can rely on eye movement (saccades, smooth, and fixations) and/or gaze direction (direction of where a person is looking).

**Gaze and commit** is a type of interaction where

- a user looks at an object (targeting), then
- perform a secondary input, such as using hand or voice

**Gaze and dwell** is a type of interaction where

- a user looks at an object (targeting), then
- keep looking at the target to select

Head-gaze and commit is a special type of interaction where a

- use target an object with their head
- perform a secondary input, such as using hand or voice

# XR Hand Menu

![{width=288,height=auto}](attachments/xr-hand-menu.jpeg)

— source: [learn.microsoft.com/en-us/windows/mixed-reality](https://learn.microsoft.com/en-us/windows/mixed-reality)

A technique that allows the user to quickly bring up hand-attached UI. It is accessible anytime. It can be shown and hidden easily and is great for quick actions.

# XR Hand-based interaction

[[/notes/XR Direct Manipulation]]

XR Direct Manipulation

XR Point and Commit

# XR Hand-free Interaction Model

This model includes:

[[/notes/XR Voice Interaction]]

[[/notes/XR Gaze-based Interaction]]

It can be practical for some scenarios. For example, users’ hands can be busy, hand fatigue or disability, or tight spaces. In this case, voice- and eye-based interactions can be useful.

# XR Interaction Models

No matter how beautiful an XR app is, it can be useless without interaction.

- Hand
- Eye
- Voice

The interaction models are mental models to allow users to manipulate objects in XR to complete tasks and workflows. Overall, there are four interaction models

- Hand-based
- Motion controller-based
- Voice-based
- Gaze-based

# XR Motion Controllers Interaction Model

![{width=281,height=auto}](attachments/hands-and-controllers-motion-controllers.jpg)

— source: [learn.microsoft.com/en-us/windows/mixed-reality](https://learn.microsoft.com/en-us/windows/mixed-reality)

Motion controllers are hardware accessories that allow users to take actions in a 3D XR space. This includes:

- Manipulating objects
- Locomotion
- Teleportation

# XR Point and Commit

![{width=281,height=auto}](attachments/hands-and-controllers-point-and-commit.jpg)

— source: [learn.microsoft.com/en-us/windows/mixed-reality](https://learn.microsoft.com/en-us/windows/mixed-reality)

Point and commit an XR model that allows users to target, select, and manipulate **out-of-reach** objects in XR. It is also called “far” interaction. It is unique to XR as we don’t interact with objects this way in the real world. It is a two-state interaction, where first user points with hands (or controllers) and then commits to perform an interaction.

# XR Voice Interaction

![{width=281,height=auto}](attachments/ux_hero_voicecommand.jpg)

— source: [learn.microsoft.com/en-us/windows/mixed-reality](https://learn.microsoft.com/en-us/windows/mixed-reality)

This model is part of the

XR Hand-free model

. This can be seen as a "_see it, say it_" interaction where the user can interact with objects and elements of the scene by talking out loud. Similar to

XR Point and Commit

, the head or the Gaze (see

XR Gaze-based Interaction

) is the means to target objects. Some interactions might not require targeting.

Voice interaction might not be practical in louder conditions.

# C# Language Basics

---

# C# Arrays Data Types

Arrays are used to store multiple values in a single variable, instead of declaring separate variables for each value. Arrays are typed:

```js
int[] numbers = { 1, 2, 3, 4, 5 };
string[] fruits = { "Apple", "Banana", "Cherry" };
```

We access an array element by index number

```js
string firstElement = fruits[0];

Console.WriteLine(firstElement); // outputs Apple
```

We can change the value of a specific element by index number

```js
fruits[0] = "Papaya";
```

We can use `Length` to find the number of elements in an array

```js
Console.WriteLine(fruits.Length);
```

##

# C# Conditional Statements

C# provides many conditional statements to control the flow of a program based on certain logical conditions.

ce concept

- if condition
- else-if condition
- else condition
- switch

## Logical statements

The condition should be a logical statement that resolves into a boolean, either true or false. Here are some examples:

- Less than: x < y
- Less than or equal to: 2 <= 5
- Greater than: a > b
- Greater than or equal to: p >= q
- Equal to d == d
- Not Equal to: a != z

## Conditions

- Use `if` to specify a block of code to be executed, if a specified condition is true
- Use `else` to specify a block of code to be executed, if the parent condition is false
- Use `else if` to specify a new condition to test, if the parent condition is false
- Use `switch` to specify many alternative blocks of code to be executed depending on the `case` statement

## Examples

```js
// if

int i = 10, j = 20;

if (i < j)
{
    Console.WriteLine("i is less than j");
}

if (i > j)
{
    Console.WriteLine("i is greater than j");
}

// if else

int time = 3;
if (time <= 2)
{
  Console.WriteLine("Good morning.");
}
else
{
  Console.WriteLine("Good afternoon.");
}
// Outputs "Good evening."

// if else if
int time2 = 22;
if (time2 < 10)
{
  Console.WriteLine("Good morning.");
}
else if (time2 < 18)
{
  Console.WriteLine("Good afternoon.");
}
else
{
  Console.WriteLine("Good evening.");
}

int day = 5;
switch (day)
{
  case 1:
    Console.WriteLine("Monday");
    break;
  case 2:
    Console.WriteLine("Tuesday");
    break;
  case 3:
    Console.WriteLine("Wednesday");
    break;
  case 4:
    Console.WriteLine("Thursday");
    break;
  case 5:
    Console.WriteLine("Friday");
    break;
  case 6:
    Console.WriteLine("Saturday");
    break;
  case 7:
    Console.WriteLine("Sunday");
    break;
}
// Outputs "Friday"
```

# C# Loops

Loops execute a block of code as long as a specified condition is true.

## While

```js
while (condition) {
  // code block to be executed
}
```

```js
int i = 0;
while (i < 5)
{
  Console.WriteLine(i);
  i++;
}
```

## Do while

A do-while loop executes the code block once, before checking if the condition is true, then it will iterate as long as the condition is true.

```js
do {
  // code block to be executed
  // code block is executed first...
} while (condition);
```

```js
int i = 0;
do
{
  Console.WriteLine(i);
  i++;
}
while (i < 5);
```

## For

A for loop can be suitable when we know the number of iterations in advance.

```js
for (statement 1; statement 2; statement 3)
{
  // code block to be executed
}
```

- **Statement 1** is executed one time before the execution of the code block
- **Statement 2** is executed every time and defines the condition for executing the code block (when it is true, otherwise we exit the loop)
- **Statement 3** is executed every time after the code block has been executed

```js
for (int i = 0; i < 5; i++)
{
  Console.WriteLine(i);
}
```

## Foreach

A foreach loop is used to loop through elements in an **array**:

```js
foreach (type variableName in arrayName)
{
  // code block to be executed
}
```

```js
string[] fruits = { "Apple", "Banana", "Cherry" };

foreach (string fruit in fruits)
{
  Console.WriteLine(fruit);
}
```

## Break

Similar, to switch, the `break` statement can be used to jump out of a **loop**. It is always used with a condition.

```csharp
for (int i = 0; i < 10; i++)
{
  if (i == 4)
  {
    break;
  }
  Console.WriteLine(i);
}
```

## Continue

Similar to skips the current iteration in the loop, if the specified condition is true, and continues with the next iteration in the loop.

```js
for (int i = 0; i < 10; i++)
{
  if (i == 4)
  {
    continue;
  }
  Console.WriteLine(i);
}
```

# C# Non-Primitive Data Types

## Class

Also explained in C# OOP unit, classes are template types that encapsulate fields (data) and methods.

```js
class Game

{

// Fields

public string Name;

public int Score;

// Constructor

public Game(string name, int score)

{

Name = name;

Score = score;

}

// Method

public void DisplayInfo()

{

Console.WriteLine($"Name: {Name}, Score: {Score}");

}

}

// Creating an instance of the class

Person game = new Game("Sara", 30);

// Accessing fields and invoking methods

string gameName = game.Name;

game.DisplayInfo();
```

## Structure

A structure type (or struct type) is a value type that can encapsulate data and related functionality.

```js
public struct Coords

{

public Coords(double x, double y)

{

X = x;

Y = y;

}

public double X { get; }

public double Y { get; }

public override string ToString() => $"({X}, {Y})";

}
```

## Enumeration

An enumeration type (or enum type) is a value type defined by a set of named integral constants, representing a group of related values.

```js
enum Days

{

Sunday, // 0

Monday, // 1

Tuesday, // 2

Wednesday, // 3

Thursday, // 4

Friday, // 5

Saturday // 6

}
```

## Collections

C# allows many types of collections to handle groups of related objects, such as List, SortedList, ArrayList, Stack, Queue, Dictionary, and Hashtable.

You can learn more about them here:

<https://www.tutorialsteacher.com/csharp/csharp-collection>

# C# Primitive Data Types

There are several built-in primitive data types in C#. Each data type has its range of values and properties (methods). Here are the most important ones:

## Integer types

- `int` : for integers, whole numbers without decimals, such as 0; 1; 34; 235; -253
- `byte` : 8 bit unsigned integer (range from **0 to 255)**
- `short` : 16-bit signed integer (range from −32,768 to 32,767)
- `long` : 64-bit signed integer (range from 0 and a maximum value of (2^64)-1)

## Floating-point types

- `float` : for floating point numbers, with decimals, such as 0.34; 124.1; -5.6
- `double` : same as float but with a higher floating point precision

## Char, boolean, and string types

- `char` - for single characters (a letter), such as 'a'; 'B'; 'C'. Notice that char values are surrounded by single quotes
- `bool` - for boolean values either true or false
- `string` - for text or string, such as "Hello World" or @-quotes, @"Hellow World n Learning " . Notice that string values are surrounded by double quotes or using the @ symbol (verbatim identifier), which allows escape sequences in a string.

# C# Static Typing

Static typing refers to a programming language feature where everything is typed. This means that the developers should declare the types of variables, expressions, and functions. The compiler checks the types at compile-time, ensuring that type-related errors are caught before the program is executed.

Most IDEs rely on this feature to provide IntelliSense and better developer experience, such as code completion, content assistance, information about parameters and methods, member lists, and so on.

# C# Unsafe Code

> Most of the C# code you write is "verifiably safe code." *Verifiably safe code* means .NET tools can verify that the code is safe. In general, safe code doesn't directly access memory using pointers. It also doesn't allocate raw memory. It creates managed objects instead.
>
> C# supports an [`unsafe`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/unsafe) context, in which you may write *unverifiable* code. In an `unsafe` context, code may use pointers, allocate and free blocks of memory, and call methods using function pointers. Unsafe code in C# isn't necessarily dangerous; it's just code whose safety cannot be verified.
>
> — <https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code>

Some of the code that runs in Unity, might require “unsafe code” context. Unity supports unsafe code, with we can toggle in “Project Settings.”

# C# Variables, Fields, and Properties

## Variables

A variable is a container of a value. We declare variables to store values that we accessed and modify in a program.

In C#, variables are typically defined inside functions or blocks of code, and they only exist during the execution of that function or block. Once the function or block finishes executing, variables are cleaned out.

En C#, les variables sont généralement définies à l'intérieur des fonctions ou des blocs de code, et elles n'existent que pendant l'exécution de cette fonction ou de ce bloc. Une fois que la fonction ou le bloc a terminé son exécution, les variables sont supprimées.

We can use keywords, such as `var` to declare variables. “Var” is a shorthand for “let” with the type; the compiler will infer the type of the variable.

```js
var speed = 3.3f;
var index = 3;
var amount = 2.2;
```

We can also create typed variables such as:

```js
float speed = 3.3f;
int index = 3;
double amount = 123.4567890123456789;
bool isCheck = true;
char firstChar = 'a';
string name = "hello C#";
```

## Fields

In C#, fields are variables that are declared within a class. Like variables, they are used to store data. However, they have visibility:

```js
public class MyClass
{
    // public field
    public int myField;


}
```

## Properties

Properties are methods to access the state of an object by encapsulating fields. They consist of a getter or a setter.

```js
public class MyClass
{
    // Private field
    private int myField;

    // Property with getter and setter
    public int MyProperty
    {
        get { return myField; }
        set { myField = value; }
    }

    // Auto-implemented property (shortened syntax)
    public string AnotherProperty { get; set; }
}
```

# C# Visibility

Visibility in C# refers to the accessibility or scope of members of a class (or struct), such as fields, methods, and properties. C# provides several access modifiers to determine which parts of the code can access a particular member. The primary access modifiers are:

La visibilité en C# fait référence à l'accessibilité ou à la portée des membres d'une classe (ou struct), tels que les champs, les méthodes et les propriétés. C# offre plusieurs modificateurs d'accès pour déterminer quelles parties du cod d'accès sont

peuvent mem principaux modificateursbre par. Lesticulieraccéder à un

1.  **public:** The member is accessible from any other code
2.  **private:** The member is accessible only within the body of the class or the struct in which it is declared
3.  **protected:** The member is accessible within its declaring class or struct and by derived classes (inheritance)

Here, PublicField and PublicMethod are accessible from anywhere, including outside the class:

```js

public class MyClass
{
    // Public field
    public int PublicField = 10;

    // Public method
    public void PublicMethod()
    {
        Console.WriteLine("This is a public method.");
    }
}
```

Here, PrivateField and PrivateMethod are only accessible within the MyClass class:

```js

public class MyClass
{
    // Private field
    private int PrivateField = 20;

    // Private method
    private void PrivateMethod()
    {
        Console.WriteLine("This is a private method.");
    }

    // Public method calling the private method
    public void AccessPrivateMethod()
    {
        PrivateMethod(); // Accessible within the same class
    }
}
protectedField and ProtectedMethod are accessible in the MyDerivedClass because it derives from MyBaseClass.
```

Here ProtectedField and ProtectedMethod are accessible in the MyDerivedClass because they derive from MyBaseClass.

```js
public class MyBaseClass
{
    // Protected field
    protected int ProtectedField = 30;

    // Protected method
    protected void ProtectedMethod()
    {
        Console.WriteLine("This is a protected method.");
    }
}

public class MyDerivedClass : MyBaseClass
{
    // Public method calling the protected method
    public void AccessProtectedMethod()
    {
        ProtectedMethod(); // Accessible in derived class
    }
}
```

# What is C#?

C# (pronounced C-sharp) is an Object-Programming Language (OOP) developed by Microsoft, as part of the .NET framework. **Unity** uses [Mono](https://www.mono-project.com/), an open-source runtime of C#. Mono is based on the [ECMA](https://ecma-international.org/) standard of C#.

ECMA is an international industry association dedicated to the standardization of information and communication systems. ECMA maintains specifications for different systems and languages, including, for example, ECMAScript, the standard for JavaScript.

## Features of C\#

- OOP
- Static typing (see Static Typing in C\\# )

## Example of C# program

Here is an example of a C# program. Don’t worry if you don’t understand all the features of the language. Just follow along, we will get into most aspects in the following units.

```js
// Import System collections
using System.Collections;

// Define a class named MoveCare
public class MoveCare
{
    // Public variable to represent care health, with an initial value of 5
    public float careHealth = 5;

    // Private variable to track whether the care is destroyed
    private bool isDestroyed = false;

    // Method to apply damage to the care's health
    void ApplyDamage(float damage)
    {
        // Decrease careHealth by the specified damage amount
        careHealth -= damage;

        // Check if careHealth is less than or equal to 0 and the care is not already destroyed
        if (careHealth <= 0 && !isDestroyed)
        {
            // Set the isDestroyed flag to true
            isDestroyed = true;

            // Call the Destroying method to handle destruction-related logic
            Destroying();
        }
        else
        {
            // If the care is not destroyed, call the Damaging method to handle damage-related logic
            Damaging();
        }
    }

    // Virtual method to handle damage-related logic (to be overridden by derived classes)
    public virtual void Damaging()
    {
        // This method can be overridden in derived classes to implement custom damage logic for the care
    }

    // Virtual method to handle destruction-related logic (to be overridden by derived classes)
    public virtual void Destroying()
    {
        // This method can be overridden in derived classes to implement custom destruction logic for the care
    }
}
```

## Learn more

- link 1
- link 2
- link 3

# What is OOP in C#?

C# is an object-oriented programming (OOP) language that supports various OOP features. OOP features are **_design patterns_** (meaning, good practices). We find them in almost all OOP languages. Here are some of the most important ones, with examples using C# syntax:

## Classes and objects

Classes are templates that define the properties and methods of objects. Objects are instances of classes.

```js
class Car
{
    // Properties
    public string Model;
    public int Year;

    // Method or behavior
    public void StartEngine()
    {
        Console.WriteLine("Engine started!");
    }
}
```

To create objects from a class (template)

```js
// Creating Car objects or instances
Car myCar = new Car();

Car myCar2 = new Car();
```

## **Encapsulation**

Encapsulation is the technique of enabling access to properties using well-defined methods, rather than direct access. Often, the access methods are the getters and setters. Encapsulation protects and isolates the code.

- A **getter** is a public method that enables read access to private property
- A **setter** is a public method that enables write access to private property

In the below example, the balance property is `private` and has a getter (`GetBalance`) and a setter (\`SetBalance\`).

```js
class BankAccount
{
    private decimal balance;

    // getter
    public decimal GetBalance()
    {
        return balance;
    }

   // setter
    public decimal SetBalance(decimal amount)
    {
        this.balance = amount;
    }

    public void Deposit(decimal amount)
    {
        balance += amount;
    }

    public void Withdraw(decimal amount)
    {
        if (amount <= balance)
            balance -= amount;
        else
            Console.WriteLine("Insufficient funds!");
    }
}
```

## Inheritance

Inheritance allows a class to inherit properties and methods of another class.

- The class that we inherit from is called a **superclass** or **base class**
- The class that inherits another class is called a **subclass** or **derived class**

In most programming languages a class can inherit only one class. A pseudo-form of multiple inheritance can be achieved using interfaces.

In C# we use “:” to implement inheritance

```js
class DerivedClass : BaseClass { /* ... */ }
```

```js
class Animal
{
    public void Eat()
    {
        Console.WriteLine("Animal is eating.");
    }
}

// Dog class will inherit methods that are not private.
// Here Eat method is inherited
class Dog : Animal
{
    public void Bark()
    {
        Console.WriteLine("Dog is barking.");
    }
}

Dog myDog = new Dog();

// inherited method
myDog.Eat()

myDog.Bark()
```

## **Polymorphism**

Polymorphism is a technique to use different types through a single interface. One approach to polymorphism is providing the same name of a function, with either different:

1.  Implementations,
2.  Return types, or
3.  Arguments (number or types)

The name of the function is the same, which provides a single interface for calling the function. During the execution, an implementation is selected depending on the actual context, return types, and arguments being referred to.

We can distinguish between two types of polymorphism.

- **Overloading**: When multiple methods in the same class have the _same name_ but different arguments (either a different number arguments of or different types of arguments)
- **Overriding**: When a subclass provides an implementation for a method that is already defined in its superclass (or interface)

```js
// *** Overloading ***
// -------------------

class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}

// Create an instance of the Calculator class
Calculator myCal = new Calculator();

// Use method overloading
int result1 = myCal.Add(5, 10);
double result2 = myCal.Add(3.5, 7.2);
```

```js
// *** Overriding ***
// -------------------

class Animal
{
    public virtual void MakeSound()
    {
        Console.WriteLine("Animal makes a sound.");
    }
}

class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Dog barks.");
    }
}

// Create instances of Animal and Dog classes
Animal myAnimal = new Animal();
Dog myDog = new Dog();

// Use method overriding
myAnimal.MakeSound(); // Output: Animal makes a sound.
myDog.MakeSound();    // Output: Dog barks.
```

```js
// *** Similar to overriding, with interface ***
// ---------------------------------------------

interface IDrawable
{
    void Draw();
}

class Circle : IDrawable
{
    public void Draw()
    {
        Console.WriteLine("Drawing a circle.");
    }
}

class Square : IDrawable
{
    public void Draw()
    {
        Console.WriteLine("Drawing a square.");
    }
}

// Create instances of Circle and Square classes
IDrawable myCircle = new Circle();
IDrawable mySquare = new Square();

// Use polymorphic behavior
myCircle.Draw(); // Output: Drawing a circle.
mySquare.Draw(); // Output: Drawing a square.
```

## **Abstraction**

Abstraction involves representing complex entities or ideas using simpler interfaces. The goal is to hide the implementation details of an object and show only the relevant features (an API or what the object can do).

Abstraction can:

- Make system design (code) less complex, and
- Provide developers with a clear view of objects, interfaces, and their interactions

In the below example, we create an abstract class. An abstract class can declare an abstract method. An abstract method declares only the return type and arguments —not the implementation.

```js
// abstract class can have an abstract method
abstract class Shape
{
   // abstract method, there is no implementation
    public abstract void Draw();
}

class Circle : Shape
{
    public override void Draw()
    {
        Console.WriteLine("Drawing a circle.");
    }
}
```

## **Interfaces**

An interface declares a set of methods (their types and arguments) that classes should implement. An interface is like a contract for a complex type or an API. Similar to inheritance, we use “:” to implement interfaces.

Unlike inheritance, a class can implement multiple interfaces.

In the below example, `IDrawable` is an interface that declares the method `Draw`. The `Circle` class implements the interface and the Draw function.

```js
interface IDrawable
{
    void Draw();
}

class Circle : IDrawable
{
    public void Draw()
    {
        Console.WriteLine("Drawing a circle.");
    }
}
```

## Genericity

A technique for creating generic classes and methods that can work with multiple data types.

```js
// generic class

public class GenericClass<T>
{
    public T Value { get; set; }
}


// using it
GenericClass<int> integerClass = new GenericClass<int>();
integerClass.Value = 10;

GenericClass<string> stringClass = new GenericClass<string>();
stringClass.Value = "Hello";
```

```js
// generic method

public static T Add<T>(T x, T y)
{
    return x + y;
}

// using it
int sum = Add(5, 10);
double product = Add(3.5, 2.5);
```

```js
// generic interface

public interface IGenericInterface<T>
{
    void DoSomething(T parameter);
}

// implementing the interface ...
public class MyClass : IGenericInterface<int>
{
    public void DoSomething(int parameter)
    {
        Console.WriteLine("Parameter: " + parameter);
    }
}

// using ...

IGenericInterface<int> myObj = new MyClass();
myObj.DoSomething(5);
```

## Delegation

A technique by which an object delegates specific tasks to other objects. It enables modular collaboration between objects without having a direct dependency on each other.

```js
using System;

// Interface representing the task to delegate
public interface ISender
{
    void SendMessage(string message);
}


// Email implementation of the task
public class EmailSender : ISender
{
    public void SendMessage(string message)
    {
        // Send email logic goes here
    }
}

// SMS implementation of the task
public class SmsSender : ISender
{
    public void SendMessage(string message)
    {
        // Send SMS logic goes here
    }
}


// Class responsible for delegating tasks
public class MessageHandler
{
    private readonly ISender _sender;

    public MessageHandler(ISender sender)
    {
        _sender = sender;
    }

    public void HandleMessage(string message)
    {
        _sender.SendMessage(message);
    }
}

public class Program
{
    public static void Main()
    {
        var emailSender = new EmailSender();
        var smsSender = new SmsSender();

        var messageHandler = new MessageHandler(emailSender);
        messageHandler.HandleMessage("Email message");

        messageHandler = new MessageHandler(smsSender);
        messageHandler.HandleMessage("SMS message");
    }
}
```

## Reflection

Reflection is a technique that allows developers to inspect and interact with runtime metadata, such as:

- Types (classes, interfaces, enums, etc.), and
- Members (properties, methods, etc.)

For example, using reflection, developers can

- Inspecting types, and members: Retrieve runtime metadata, such as the types and members it contains, and even modify certain aspects of the assembly itself
- Creating and manipulating objects dynamically: Create instances of types at runtime and invoke their methods
- Extending existing libraries: Reflection can be used to extend existing libraries by adding new functionality to existing types

```js
using System;
// import Reflection package
using System.Reflection;

class Program
{
    static void Main()
    {
        Type type = typeof(string);

        // Display type information
        Console.WriteLine($"Type Name: {type.Name}"); // output: Type Name: String
        Console.WriteLine("Methods:");

       // output: all methods in String class
        foreach (MethodInfo method in type.GetMethods())
        {
            Console.WriteLine($"  {method.Name}");
        }
    }
}
```

```js
using System;
using System.Reflection;

class MyClass
{
    public void DisplayMessage()
    {
        Console.WriteLine("Hello, Reflection!");
    }
}

class Program
{
    static void Main()
    {
        Type type = typeof(MyClass);

        // Create an instance dynamically
        object instance = Activator.CreateInstance(type);

        // Invoke a method on the dynamically created instance
        MethodInfo method = type.GetMethod("DisplayMessage");
        method.Invoke(instance, null);
    }
}
```

# Unity XR Concepts - Part 1

---

# Unity AR Foundation

AR Foundation is a developer framework for creating AR/MR applications. It supports different provider plugins:

- ARCore for Android devices
- ARKit for iOS devices
- OpenXR for Hololens 2
- Meta OpenXR for Meta Quest

## AR Features

AR Foundation has built-in scripts and managers for a wide range of features for MR applications.

| Feature                                                                                                                                  | Description                                                                                |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [Session](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/session.html)                                  | Enable, disable, and configure AR on the target platform.                                  |
| [Device tracking](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/device-tracking.html)                  | Track the device's position and rotation in physical space (such as hand-held, head-worn). |
| [Camera](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/Camera/camera.html)                             | Render images from device cameras and perform light estimation.                            |
| [Plane detection](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/plane-detection.html)                  | Detect and track flat surfaces.                                                            |
| [Image tracking](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/image-tracking.html)                    | Detect and track 2D images.                                                                |
| [Object tracking](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/object-tracking.html)                  | Detect and track 3D objects.                                                               |
| [Face tracking](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/face-tracking.html)                      | Detect and track human faces.                                                              |
| [Body tracking](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/api/UnityEngine.XR.ARFoundation.ARHumanBodyManager.html) | Detect and track a human body.                                                             |
| [Point clouds](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/point-clouds.html)                        | Detect and track feature points.                                                           |
| [Raycasts](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/raycasts.html)                                | Cast rays against tracked items.                                                           |
| [Anchors](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/anchors.html)                                  | Track arbitrary points in space.                                                           |
| [Meshing](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/meshing.html)                                  | Generate meshes of the environment.                                                        |
| [Environment probes](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/environment-probes.html)            | Generate cubemaps of the environment.                                                      |
| [Occlusion](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/occlusion.html)                              | Occlude AR content with physical objects and perform human segmentation.                   |
| [Participants](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/participant-tracking.html)                | Track other devices in a shared AR session.                                                |

## AR Managers

AR Foundation provides different managers that enable different AR features in an application. For example, if your application requires “**plane detection**”, we can use **AR Plane Manager**.

### Adding AR managers to your scene

Most AR managers are added to the GameObject **XR Origin**.

1.  Select XR Origin
2.  Click **Add Component** button
3.  Search by name and select the manager to be added

![{width=281,height=auto}](attachments/xr-origin-ar-managers.png)

Many AR managers detect and track objects in the real environment. They are called *trackable managers. *A *trackable* is a special component representing anything that can be detected and tracked in the real world. Examples of objects that we can track include planes, point clouds, anchors, environment objects, faces, human bodies, images, and 3D objects.

| Trackable Manager                                                                                                                                                           | Purpose                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| [ARPlaneManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/plane-detection.html#ar-plane-manager-component)                           | Detect and track surfaces.                  |
| [ARTrackedImageManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/image-tracking.html#ar-tracked-image-manager-component)             | Detect and track 2D images.                 |
| [ARTrackedObjectManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/object-tracking.html#ar-tracked-object-manager-component)          | Detect and track 3D objects.                |
| [ARFaceManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/face-tracking.html#ar-face-manager-component)                               | Detect and track human faces.               |
| [ARHumanBodyManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/body-tracking.html#ar-human-body-manager-component)                    | Detect and track a human body.              |
| [ARPointCloudManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/point-clouds.html#ar-point-cloud-manager-component)                   | Detect and track feature points.            |
| [ARRaycastManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/raycasts.html#ar-raycast-manager-component)                              | Repeats a raycast every frame.              |
| [ARAnchorManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/anchors.html#ar-anchor-manager-component)                                 | Track an arbitrary point in space.          |
| [AREnvironmentProbeManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/environment-probes.html#ar-environment-probe-manager-component) | Generate cubemaps of the environment.       |
| [ARParticipantManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/features/participant-tracking.html#ar-participant-manager-component)          | Track other devices in a shared AR session. |

## Want to learn more

The documentation of AR Foundation is a great place to learn more:

<https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/index.html>

# Unity AR Foundation Core Concepts

## AR Session

Manager of XR session. It enables or disables XR on the target device.

![{width=691,height=auto}](attachments/ar-session.png)

## XR Origin

Manager of objects and tracking features in the scene. It processes, computes, and updates objects’ position, orientation, and scale — on the movement of the camera (player or device).

![{width=703,height=auto}](attachments/xr-origin.png)

## Camera

Camera: Player’s viewport in an XR scene.

![{width=715,height=auto}](attachments/xr-camera.png)

# Unity XR Trackable Managers

![{width=518,height=auto}](attachments/sample-simple-ar.png)— source: unity.com

In AR Foundation, a "**trackable**" is anything that can be detected and tracked in the real world. Planes, point clouds, anchors, environment probes, faces, images, and 3D objects are all examples of trackable.

Each trackable has a trackable manager. All the trackable managers must be on the same `GameObject` as the AR Session Origin (XR Origin). This is because the session origin defines the transform to which all the detected trackables are relative. The trackable managers use the session origin to place the detected trackable in the correct place in the Unity scene graph.

- **_Anchor_**: A fixed pose (consisting of location and rotation) in the physical environment (controlled by the **_AR Anchor Manager_** component). This is also known as a Reference Point.

- **_Reflection Probe_**: Environment reflection probes for rendering shiny surface materials (controlled by the **AR Environment Probe Manager** component).

- **_Face_**: A human face detected by the AR device (controlled by the AR Face Manager component).

- **_Human Body_**: A trackable human body and the body's skeleton (controlled by the **AR Human Body Manager** component).

- **_Image_**: A 2D image that has been detected and tracked in the environment's **AR Tracked Image Manager** component.

- **_Participant_**: Another user (device) in a collaborative session.

- **_Plane_**: A flat plane, usually horizontally or vertically inferred from the point cloud

  (controlled by the **AR Plane Manager** component).

- **_Point Cloud_**: A set of depth points detected by the AR device (controlled by the **AR Point Cloud Manager** component).

- **_Object_**: A 3D object detected and tracked in the environment (controlled by the **AR Tracked Object Manager** component).

# Unity Universal Render Pipeline

![{width=420,height=auto}](attachments/urp.png)— source: Unity Hub templates

In Unity, developers can customize how the graphics system renders its frames. URP is a pipeline created on the top Scriptable Render Pipelines. The Scriptable Render Pipeline (SRP) system gives developers fine-grained control over what rendering features the engine should and should not enable, which allows them to meet certain performance and visual quality for a project.

# Unity XR Plug-in Management

Unity's XR Plugin Management is a system that allows developers to enable and configure the plug-ins needed for the XR devices and platforms using the Unity Editor.

You can enable and configure XR Plug-in Management

- Edit | Projet Settings | XR Plug-in Management

![{width=281,height=auto}](attachments/xr-plugin-management.png)

| Label | Setting                       | Purpose                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ----- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A     | **Build target tabs**         | A tab is shown for each platform build target installed for the current Unity Editor. You can add additional platform support modules with the Unity Hub.                                                                                                                                                                                                                                                                                                                                                                                                      |
| B     | **Initialize XR on Startup**  | Whether the game or application should start in XR mode immediately. If disabled, then your application logic is responsible for initializing XR at the appropriate time. For example, your app could start with a normal desktop display and then switch to XR on demand. See [:u[Automatic XR loading]]\([https://docs.unity3d.com/Packages/com.unity.xr.management@4.3/manual/EndUser.html#automatic-xr-loading) for](<https://docs.unity3d.com/Packages/com.unity.xr.management@4.3/manual/EndUser.html#automatic-xr-loading)%C2%A0for>) more information. |
| C     | **Plug-in Providers**         | The list of known XR provider plug-ins. This list contains the plug-ins officially supported by Unity or its strategic partners as well as any third-party provider plug-ins you have installed with the Package Manager. When you enable a provider plug-in, Unity adds the associated package to the project if it is not already installed. Disabling a plug-in does not remove the package. (You can remove packages with the Package Manager.)                                                                                                            |
| D     | **Provider plug-in settings** | The settings for each installed XR provider plug-in appear in their own pages within the **XR Plug-in Management** section. For information about the available settings for a specific plug-in refer to that plug-in’s documentation. You can find a list of plug-ins and links to their documentation in [:u[Provider plug-ins]]\(<https://docs.unity3d.com/Manual/xr-support-packages.html#plug-ins>).                                                                                                                                                      |
| E     | **Project Validation**        | Displays the results of project validation checks for the plug-ins you have enabled. To view the checks, select the **Project Validation** page inside the **XR Plug-in Management** section of your **Project Settings\*\*** \*\*.                                                                                                                                                                                                                                                                                                                            |
| F     | **XR Simulation settings**    | The **AR**  Foundation package provides an **XR Simulation** feature, which lets you test AR **Scenes**  in the Unity Editor. See [:u[XR Simulation project settings]]\([https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@5.0/manual/xr-simulation/simulation-project-settings.html) for](<https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@5.0/manual/xr-simulation/simulation-project-settings.html)%C2%A0for>) a description of these settings and options.                                                                           |

> — source: <https://docs.unity3d.com/Manual/xr-plugin-management.html>

# XR Unity Raycast

Raycast is one of the main techniques used for spatial interaction and collision detection in XR. The term "raycast" refers to the process of projecting an imaginary ray (or line)

- From a starting point
- Into a specific direction in the 3D space

Raycast enables us to determine what objects or surfaces the ray intersects

# XR Unity interaction Toolkit

A component-based package for creating 3D and UI interactions in Unity. It supports different interactions, such as

- Cross-platform XR controller input: Meta Quest (Oculus), OpenXR, Windows Mixed Reality, and others
- Interaction with GameObject: Hover, Select, Focus, and Activate (see below)
- Haptic feedback through XR controllers
- Visual feedback (color rendering) to indicate possible and active interactions
- Audio feedback (sound) to indicate possible and active interactions
- Interaction with Canvas UI using XR controllers
- Utility for interacting with XR Origin and camera

These interaction states always involve two aspects:

- [Interactor](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/architecture.html#interactors)
- [Interactable](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/architecture.html#interactables)

Both are notified upon entering or exiting an interaction state.

## Interaction States

| State        | Function                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Hover**    | If an Interactable is a valid target for the Interactor its state changes to Hover. Hovering on an object signifies an intention to interact with it, but doesn't typically change the behavior of that object, though it might create a visual indicator for this change of state, like how a hovered button changes tint.                                                                                                                                                                                                                                                    |
| **Select**   | Selection requires an action such as a button or trigger press from the user to enable the Select state. When an Interactable is in the Select state, Unity considers the selecting Interactor to be interacting with it. For example, Selection can simulate picking up a grabbable object, holding a lever, or preparing to push a door that has focus via hovering.                                                                                                                                                                                                         |
| **Focus**    | An Interactable is focused when it is selected. This focus persists until another Interactable is selected or the Interactable explicitly attempts to select nothing. This state is useful for performing actions on an object. For example - gaining focus of an object and then manipulating its color in a menu.                                                                                                                                                                                                                                                            |
| **Activate** | Activation is an extra action, typically mapped to a button or trigger that affects the currently selected object. This lets the user further interact with an object they've selected. The Activate action depends on the Interactable. For example, you can use Activate to toggle a grabbable flashlight on/off or shoot a ball launcher. You can hook the component to process Activate into an action without any additional code by hooking an existing callback using the Inspector window under **Interactable Events** and then add to **Activated** via UnityEvents. |

> — source: <https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/index.html>

## Touchscreen gestures

XR Interaction Toolkit has pre-defined gestures. It is also possible to extend the package by defining your gestures.

| Gesture             | Triggered by input                                                          |
| ------------------- | --------------------------------------------------------------------------- |
| **Tap**             | User touches the screen                                                     |
| **Drag**            | User drags finger across screen                                             |
| **Pinch**           | User moves two fingers toward or away from each other along a straight line |
| **Twist**           | User rotates two fingers around a center point                              |
| **Two Finger Drag** | User drags with two fingers                                                 |

##

# XR Unity Tech Stack

![{width=281,height=auto}](attachments/unity-tech-stack.png)

# Project - Unity AR — AirPlane - Part 2

# Project - Unity AR — AirPlane - Part 1
