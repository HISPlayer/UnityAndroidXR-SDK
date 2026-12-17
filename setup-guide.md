# QuickStart Guide
Getting started with HISPlayer consists of implementing the following steps:

1. Import and configure SDKs

      1.1. Import Unity Packages
 
      1.2. Import HISPlayer SDK
 
      1.3. Configure Unity for Android

      1.4 Configure OpenXR and Android XR
   
2. HISPlayer AndroidXR Sample
   
    2.1 Import HISPlayer AndroidXR Sample

You can also use the [AI Skills](./ai-skills.md) of the SDK package to help an AI coding assistant with these steps. To use AI Skills you should import package first.   

## 1.1 Import Unity Packages

You must install a set of specific packages to ensure AndroidXR and the VR interactions work correctly.

1. In the top menu bar, go to **Window > Package Manager**.

2. In the Package Manager window, click the dropdown menu in the top-left corner (it usually says Packages: In Project by default) and select **Packages: Unity Registry**.

<p align="center">
<img src="https://github.com/user-attachments/assets/b8ddc5d3-4da6-448f-8570-3b339375e1d9">
</p>

3. Use the search bar in that says “Search in Unity Registry” to find and select each of the following packages, then click the **Install** button for each one:
    - Unity OpenXR Android XR 
    - XR Interaction Toolkit
    - XR Composition Layers    

4. Import Starter Assets:
    - In the Package Manager, select the installed **XR Interaction Toolkit** from the list.
    - On the right-side panel, click on the **Samples** tab.
    - Locate **Starter Assets** in the list and click the **Import** button next to it.

<p align="center">
<img src="https://github.com/user-attachments/assets/74c8b1d0-6be7-4f2b-8ea3-46402dbf3066">
</p>

5. Import TMP Essentials (For UI Text):
    - In the top menu bar, go to **Window > TextMeshPro > Import TMP Essential Resources**.
    - A new pop-up window will appear. Click the **Import** button.

<p align="center">
<img src="https://github.com/user-attachments/assets/94fd5675-c8e0-4124-ad34-2115e59a6c9b">
</p>

### Required Unity XR package versions (Android XR)

When you build for Android XR devices such as Samsung Galaxy XR, install these package versions or newer:

| Package | Package name | Minimum version |
|---|---|---|
| OpenXR Plugin | `com.unity.xr.openxr` | **1.18.0** |
| XR Composition Layers | `com.unity.xr.compositionlayers` | **2.6.1** |

#### How to install

Use one of these methods.

##### Option 1: Package Manager

1. Open **Window > Package Manager**.
2. Select **Unity Registry** and find **OpenXR Plugin**.
3. Open the **Version History** tab, select **1.18.0** (or newer), and click **Install** or **Update**.
4. Repeat for **XR Composition Layers**, version **2.6.1** (or newer).

##### Option 2: Install by name

1. Open **Window > Package Manager**.
2. Click **+** and select **Install package by name...**.
3. Enter `com.unity.xr.openxr` as the name and `1.18.0` as the version, then click **Install**.
4. Repeat with `com.unity.xr.compositionlayers` and `2.6.1`.

##### Option 3: Edit `Packages/manifest.json`

Add or update these lines in the `dependencies` section:

```json
"com.unity.xr.openxr": "1.18.0",
"com.unity.xr.compositionlayers": "2.6.1",
```

Save the file and return to the Unity Editor. Unity resolves the packages automatically.


## 1.2 Import HISPlayer SDK

Importing the SDK is the same as importing other normal packages in Unity. 
Select the package of _HISPlayer SDK_ and import it.

**Assets > Import Package > Custom Package > HISPlayer XR SDK unity package**

Select the package of _HISPlayer SDK_ and import it.

<p align="center">
<img width=90% src="https://github.com/user-attachments/assets/c6c6d488-2b2c-4b79-b775-dd9dffc14471">
</p>

## 1.3 Configure Unity for Android

Open the window **Tools > HISPlayer** located in the upper side of the screen > Click on Player Settings Configuration > Select **Build Target to Android** > Set all the required settings.

<p align="center">
<img width="450" src="assets/image-player-setting-configuration.png">
</p>

Setting **"Plugins folder"** will create **mainTemplate.gradle** and **gradleTemplate.properties** in your ProjectRoot\Assets\Plugins\Android. Please make sure you use the correct **mainTemplate.gradle** that is generated from our SDK. If you need to modify it, please make sure the dependencies and configurations from HISPlayer SDK's mainTemplate.gradle exist in your modified gradle file.

#### Android Target API Level
Set Target API Level to 35 or higher. (The HISPlayer settings window asks for 34 or higher, but with 34 the Gradle build can fail, and with Automatic an app crashed on a Quest 3.) By selecting a target that is not installed, Unity is going to ask you to update (in the case you don't have the SDK installed). Please, press "Update Android SDK" button.

<p align="center">
<img width="250" alt="image" src="assets/image-android-sdk-update.png">
</p>

Alternatively, you may set the Target API level to 35 or higher in the Unity project settings.

## 1.4 Configure OpenXR and Android XR

**XR Plugin Management Setup**:
1. Go to the top menu bar and click **Edit > Project Settings**.
2. In the left-hand list of the Project Settings window, scroll down and select **XR Plug-in Management**.
3. In the main panel, click on the **Android Tab**.
4. Check the box next to **OpenXR** in the Plug-in Providers list.
5. Check the box next to **Android XR feature group** in the **OpenXR**.

<p align="center">
<img width="700" src="image-2.png">
</p>

6. If a yellow/red warning triangle appears next to OpenXR, click on the **triangle icon**. A validation window will pop up. Click the **Fix All** button to automatically resolve configuration issues.

**OpenXR Settings**:
1. In the left-hand list of the Project Settings window, click on **OpenXR** (located directly under XR Plug-in Management).

<p align="center">

<img src="https://github.com/user-attachments/assets/e6ab1fac-94cd-4612-8704-f2d7ccac413b">
</p>

2. **Interaction Profiles**:
    - Look for the "Interaction Profiles" section.
    - Click the **"+" (plus)** icon under the list.
    - Select **Khronos Simple Controller Profile**. This is needed to support hand tracking.
    - Click the **"+" (plus)** icon again.
    - Select **Oculus Touch Controller Profile** or other controller profile depending on your VR headsets. This is needed to support 6DoF (Six Degrees of Freedom) controllers.

<p align="center">
<img width=800 src="image-3.png">
</p>

3. **OpenXR Feature Groups**:
    - Scroll down to the bottom of the OpenXR settings panel.
    - Check the box for **Android XR Support**. 
    - Check the box for **Composition Layer Support**. This will automatically enable **HISPlayer XR Video Layer**.

<p align="center">
<img width="680" height="720" alt="image" src="https://github.com/user-attachments/assets/2556c48a-edd0-44bd-8b17-c40346622313" />
</p>

## 2.1 Import HISPlayer AndroidXR Sample

Please, download the sample here: [**AndroidXRSample**](https://downloads.hisplayer.com/Unity/XR/HISPlayer_AndroidXR_Sample_2.3.0.unitypackage) (no need to download it if you have received it in the email). 

Before using the sample, please make sure you have followed the above steps to set-up your Unity project for AndroidXR and HISPlayer SDK. To use the sample, please follow these steps :
  - Configure OpenXR
  - Import HISPlayer SDK
  - Import HISPlayer AndroidXR Sample
  - Import TextMeshPro. Go to Unity Window > TextMeshPro > Import TMP Essential Resources
  - Open all Unity scene in Assets/AndroidXRSample/Scenes and do the following for each scene:
    - If you received a license key from HISPlayer, input the license key through the Inspector Unity window: **StreamController GameObject > HISPlayerSample component > License Key**
    - Open File > Build Settings > Add Open Scenes
  - Build and Run

To check how to set up the SDK and API usage, please refer to Assets/AndroidXRSample/Scripts/Sample/**HISPlayerSample.cs** and **StreamController** GameObject in the Editor.

## Sample Explanation and SDK Usage

### Editor Setup

The **RenderScreen** GameObject is a Quad that displays the video.

To select the rendering mode, go to **StreamController** GameObject > **HISPlayerSample** script > **MultiStreamProperties** > **Element 0** > **RenderMode**. The script automatically enables or disables the required components from the **RenderScreen** based on your selection.

The recommended **RenderMode** is **ExternalSurface** for an improved high resolution video rendering performance and DRM L1 support. For detailed setup instructions for each render mode, please refer to [**RenderModes**](/rendermodes.md).

### Scene-Specific Notes

#### SampleList Scene

Select one of sample scenes explained below.

#### HEVC_8K_ExternalSurface Scene

This scene demonstrates high-resolution video playback using **ExternalSurface** render mode.

#### HEVC_8K_RenderTexture Scene

This scene demonstrates high-resolution video playback using **RenderTexture** render mode.

#### DRM Scene

This scene demonstrates a Widevine DRM L1 protected video playback using **ExternalSurface** render mode. For more details about DRM, refer to [**DRM**](/drm.md) page.

#### 360° Scene

This scene demonstrates 360° video playback using **External Surface** render mode. **XR Layer Projection** option is set to **Equirect 360**.
<p align="center">
    <img width="544" height="325" alt="image" src="https://github.com/user-attachments/assets/63d49922-a9ac-4e6f-bcbe-5488369eae9d" />
</p>

If you want to use **RenderTexture** or **Material** render mode instead, the `RenderScreen` GameObject should use a **Sphere** as its Mesh Filter and have only a **Mesh Renderer**.

#### Stereoscopic Scene

This scene demonstrates a Left/Right stereoscopic video playback using **ExternalSurface** render mode. **XR Layer Stereo Mode** option is set to **Left Right**.
<p align="center">
    <img width="542" height="321" alt="image" src="https://github.com/user-attachments/assets/8079cfa9-7e35-431e-9dd9-a6fe19e4123e" />
</p>

For more details about stereoscopic, refer to [**Stereoscopic**](/stereoscopic.md) page.

#### 180 Stereoscopic

This scene demonstrates a 180° Left/Right stereoscopic video playback using **ExternalSurface** render mode. **XR Layer Projection** option is set to **Equirect 180** and **XR Layer Stereo Mode** option is set to **Left Right**.
<p align="center">
    <img width="542" alt="image" src="https://github.com/user-attachments/assets/2f0e4446-764a-4e5d-8ce7-25f41f14a84f" />
</p>

For more details about stereoscopic, refer to [**Stereoscopic**](/stereoscopic.md) page.

#### Multistreams

This scene demonstrates the playback of two videos at the same time using **ExternalSurface** render mode. Each video is configured as a separate element in **MultiStreamProperties**.

#### MV-HEVC

This scene demonstrates a stereoscopic **MV-HEVC** video playback using **ExternalSurface** render mode. **XR Layer Stereo Mode** option is set to **Left Right**.

For more details about MV-HEVC, refer to [**Stereoscopic**](/stereoscopic.md) page.

#### Spatial Audio Scene

Two helper GameObjects are present in the scene: **FillAudioSourceGroup** and **GetAudioSourceGroup**. Activating or deactivating them switches between the corresponding audio retrieval APIs.
<p align="center">
    <img width="300" alt="image" src="https://github.com/user-attachments/assets/5807a4b0-269c-4f92-8db6-abb5a45a11e6" />
</p>

For more information, please refer to the following [**Audio Retrieval guide**](/audio-retrieval.md).

#### Ambisonic Audio Scene

For information about Ambisonic audio support, please refer to [Ambisonic](/ambisonic.md)

### Script

Please check Assets/HISPlayerAndroidXRSample/Scripts/Sample/**HISPlayerSample.cs** script. The script must inherit from **HISPlayerManager**. It is necessary to add the **'using HISPlayerAPI;'** dependency

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using HISPlayerAPI;

public class HISPlayerSample : HISPlayerManager
{
    ...
}
```

It is necessary to call SetUpPlayer() before calling other APIs. This function initializes everything else that will be needed during the usage of HISPlayer APIs.

### Stereoscopic Video Playback
Refer to [**Stereoscopic Video**](./stereoscopic.md).

### Download Video for Offline Playback
Refer to [**Download Video Content**](./download_content.md).

## Use AI Skills (Optional)
The SDK package includes **AI skills**: files that help an AI coding assistant set up the SDK, add a player to your scene, build for your headset and fix common problems. You can use them while you follow this guide, for example to import the packages, configure OpenXR or add a video player. They are optional: you can delete the folder, and playback does not need them.

The files are in `Packages/com.hisplayer.hisplayersdk/AI/`. To start, ask your assistant to read `Skills/hisplayer-xr-setup/SKILL.md`. For how to use them, see [**AI Skills**](./ai-skills.md).

## More Information, Features and APIs
For more information about the supported features and APIs, please refer to the following [**HISPlayer API**](/hisplayer-api.md).
