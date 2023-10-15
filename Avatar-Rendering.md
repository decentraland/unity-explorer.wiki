
This section describes how Avatar are structured in unity-explorer, and how we take advantage of a custom Avatar rendering technique for maximum performance.

# Avatar structure

Each Avatar in unity-explorer is composed by an `AvatarBase` prefab and as many wearables as the player has equipped.

![image](https://github.com/decentraland/unity-explorer/assets/1999557/36b8bb68-0387-47fe-b640-e851deb5f031)

`AvatarBase` is the base GameObject prefab that drives the animation. This GameObject consists ono a bone structure and an invisible skinned mesh renderer (for documentation purposes, it has been turned on in the following image). The parent GameObject contains the Animator component, which plays the animation, moving the bones.

![image](https://github.com/decentraland/unity-explorer/assets/1999557/b1ab472b-fbf8-4601-842c-6c96ef9ca632)

'Wearables' are GameObjects that have been instantiated using the assets downloaded from the asset bundle server. These assets are downloaded as skinned mesh renderers, but this makes them non-scalable given Unity's current SMR processing. Therefore, we have to transform them into MeshRenderers (as shown in the image below) and use a custom skinning and rendering technique to achieve maximum performance.

![image](https://github.com/decentraland/unity-explorer/assets/1999557/75e43017-9ed9-4561-b367-43f4fb8670d8)


# Rendering

Avatars are rendered using a combination of Unity's Job System, a Compute Shader and the `AvatarCelShading` shader.

![image](https://github.com/decentraland/unity-explorer/assets/1999557/ee58814e-736d-4641-a966-160c0ed85133)

These systems work together to achieve the skinning and rendering of all instantiated avatars present in the Global World. Let's break it down to see more in detail how it works.

# Skinning

Explorer-alpha uses a custom solution of GPU skinning. The skinning operation is divided as follows:

![image](https://github.com/decentraland/unity-explorer/assets/1999557/e9d151d3-4694-44f1-bdc2-374bb800be0f)

Were part of the math operation is done in CPU, to be later completed in the GPU.

## Unity Job's System

Avatar animation are driven by an AvatarBase 


