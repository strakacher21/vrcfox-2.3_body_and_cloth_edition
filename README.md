# **VRCfox**
## Minimalistic furry avatar for [VRChat](https://hello.vrchat.com/) with flexible customization options.<br/>This is a fork of [vrcfox](https://github.com/trev3d/vrcfox) [(trev3d)](https://github.com/trev3d).

___
<img src="vrcfox unity project (B&C)\Assets\icons\vrcfox (B&C) thumbnail.png" alt="vrcfox (B&C) preview" width="100%">

___

# А Request
Please do not use this model to post pornographic or suggestive content.<br/>

I will also be grateful if you could indicate my and trev3d's authorship (if you ever upload/post him anywhere modified or not).

*About all possible mistakes and wishes or criticism write me safely. I will be interested to answer everything or realize that I have created some silly thing :D*

# Get
### [:arrow_forward:Download](https://github.com/strakacher21/vrcfox-2.3_body_and_cloth_edition/archive/refs/heads/main.zip)

### [:arrow_forward:Link to the VRChat avatar](https://vrchat.com/home/avatar/avtr_433942b4-d25f-4add-ad34-75c0d20e4ae1)

# Customization
The project includes the **Blend 5.3** file itself and the **Unity 2022.3.22f1** project.

The easiest way to adjust the colors is to vertex paint rather than using a texture. This works well for solid colors, but is not suitable for fancy patterns. Your avatar file size will stay small and load quickly without texture files. If you prefer to use a texture, the model has a set of **UVs**. You will need to change the **active UV layer** of each mesh to **‘UVMap (atlas) / UVMap’** and apply the texture yourself. You will also need to erase all vertex colors, as they will still appear on the default material in the Unity project!

> [!WARNING]
> **To properly export a model from Blender to Unity, use the built-in `Blender auto fbx export` custom tool in Blender!** <br>
> Click **FBX Export** in Blender’s 3D Viewport header (Workspace: **Layout**) to open the export popover.
> Press **Export FBX!** to export to Unity in one click.

The Unity project has a prefab model, as well as two scenes for **PC** and **Quest&IOS**. All prefab changes go into changing the scene. Аlso includes a script **AnimatorWizard**, that allows you to customise facial expressions, avatar blend preferences, cloth/color customisation, eye/face tracking, etc. You can disable some features to save [VRChat parameters](https://creators.vrchat.com/avatars/animator-parameters/).<br/>

**Special version.** The project also contains an alternative, non-optimized **special version** for those who want more content: round and square glasses, a spiked collar, a bow tie, a Panama, a cap and a cigarette, plus a shirt, per-item colour menus and extra body customization via AvatarLimbScaling. Expect **Poor** rating on PC and **Very poor** on Android / iOS (16 meshes, 16 materials). Use its own `avatar setup base (SV).prefab` prefab with the `av PC (SV).unity` / `av Quest & IOS (SV).unity` scenes; the assets that differ from the main variant are marked with the ` (SV)` suffix.<br/>

**Garry's Mod version (early WIP).** The repository also contains a Garry's Mod port in the `vrcfox garry's mod project (B&C)` folder. It is barely working at the moment: only the bare character is present — there are no custom first-person hands and no facial expressions.<br/>

The project also includes a [VRM file](vrcfox%20unity%20project%20(B&C)/Assets/VRM%20avatar/vrm%20file) and a pre-configured VRM scene. Refer to the [VRM setup guide](VRM-setup.md) for switching to VRM.
___

### [Main avatar performance stats for VRChat](https://creators.vrchat.com/avatars/avatar-performance-ranking-system#avatar-performance-ranking-stats)

| **Category** | **Value** |
|:--------------|:----------|
| **Platform rating** | PC / Android / iOS: **Good** |
| **Triangles** | < 10k |
| **Bones** | < 75 |
| **Phys Bones** | 5 (PC) / 4 (Quest & iOS) |
| **Material** | 1 |
| **Mesh** | 1 |
| **Audio Source** | 1 (PC) |
| **Contact Receivers** | 2 (PC) / 1 (Quest & iOS) |
| **Contact Colliders** | 3 |
| **Download size** | ± 1 MB |

## Attribution
**AnimatorWizard** script uses the [v3-animator-as-code](https://github.com/hai-vr/av3-animator-as-code) [(hai-vr)](https://github.com/hai-vr) package to set up animators.

**Parameter Compressor** is based on the ideas behind [LauraParamCompressor](https://github.com/LauraRozier/LauraParamCompressor) [(LauraRozier)](https://github.com/LauraRozier).

Also uses parts of [VRLabs Avatars 3.0 Manager](https://github.com/VRLabs/Avatars-3.0-Manager) [(AnimatorCloner)](https://github.com/VRLabs/Avatars-3.0-Manager/blob/main/Editor/AnimatorCloner.cs) to “reset” AnimatorWizard-generated FX/Gesture/Additive controllers and remove hidden garbage that accumulates in animator assets over time.

The automatic export script from Blender to Unity was taken from the [Blender-auto-fbx-export](https://github.com/strakacher21/Blender-auto-fbx-export) [(strakacher21)](https://github.com/strakacher21) repository.