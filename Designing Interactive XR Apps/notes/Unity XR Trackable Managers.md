---
type: NoteCard
createdAt: null
viewedAt: 2025-01-06T09:39:53.811Z
---

# Unity XR Trackable Managers
![{width=518,height=auto}](attachments/sample-simple-ar.png)— source: unity.com

In AR Foundation, a "**trackable**" is anything that can be detected and tracked in the real world. Planes, point clouds, anchors, environment probes, faces, images, and 3D objects are all examples of trackable.

Each trackable has a trackable manager. All the trackable managers must be on the same `GameObject` as the AR Session Origin (XR Origin). This is because the session origin defines the transform to which all the detected trackables are relative. The trackable managers use the session origin to place the detected trackable in the correct place in the Unity scene graph.

*   ***Anchor***: A fixed pose (consisting of location and rotation) in the physical environment (controlled by the ***AR Anchor Manager*** component). This is also known as a Reference Point.

*   ***Reflection Probe***: Environment reflection probes for rendering shiny surface materials (controlled by the **AR Environment Probe Manager** component).

*   ***Face***: A human face detected by the AR device (controlled by the AR Face Manager component).

*   ***Human Body***: A trackable human body and the body's skeleton (controlled by the **AR Human Body Manager** component).

*   ***Image***: A 2D image that has been detected and tracked in the environment's **AR Tracked Image Manager** component.

*   ***Participant***: Another user (device) in a collaborative session.

*   ***Plane***: A flat plane, usually horizontally or vertically inferred from the point cloud

    (controlled by the **AR Plane Manager** component).

*   ***Point Cloud***: A set of depth points detected by the AR device (controlled by the **AR Point Cloud Manager** component).

*   ***Object***: A 3D object detected and tracked in the environment (controlled by the **AR Tracked Object Manager** component).

