Other Languages: [繁體中文](https://github.com/laplamgor/kantai3d/blob/main/README.zh-Hant.md) [日本語](https://github.com/laplamgor/kantai3d/blob/main/README.ja.md)

> Related Repositories:
> * Install Option A (PC Chrome): [Chrome Extension](https://github.com/laplamgor/kantai3d-chrome-extension)
> * Install Option B (PC [poi](https://github.com/poooi/poi)): [Poi Viewer Plugin](https://github.com/laplamgor/kantai3d-poi-plugin)
> * ~~Install Option C (PC Proxy): [KanColle Cache Proxy Patcher](https://github.com/laplamgor/kantai3d-kccp-patcher)~~ (discontinued)
> * Install Option D (Android): [GotoBrowser (2.6 or newer)](https://github.com/antest1/GotoBrowser) - Kantai3D available in its setting page
> * Runtime Metadata & Archive: [Kantai3D Depth Maps / metadata2.md](https://github.com/laplamgor/kantai3d-depth-maps) (hosts the unified v5.0 runtime patch; ~~manual depth map library deprecated~~)
> * [Depth Map Generator (Apple Depth Pro 2)](https://github.com/laplamgor/kantai3d-depth-gen)
> * ~~For Contributors: [Web-based Depth Map Editor](https://github.com/laplamgor/kantai3d-online-editor)~~ (deprecated for contributions; still usable for previewing or custom non-game CGs)


# Kantai3D
Kantai3D is a third-party mod for Kancolle - Kantai Collection. It brings true Perspective 3D effects and interactive jiggle physics to your secretaries.


### 1. Perspective 3D effect (Upgraded in v5.0):
![ezgif-5-acf95d0da0e8](https://user-images.githubusercontent.com/11514317/144702625-fcf94f94-adc7-4741-b098-976cf757c556.gif)
![ezgif-5-651e1f9db9ac](https://user-images.githubusercontent.com/11514317/144702627-36642582-4b92-4af7-8c58-613d7acca56e.gif)

It is NOT Live2D. It uses a custom Parallax Occlusion Mapping (POM) shader with **16-bit depth precision** to simulate 3D light ray occlusion.

In **v5.0**:
- **Perspective 3D Pivot**: Rotates the secretary CG around its center in 3D space instead of a flat orthographic tilt, while preserving exact source-image identity at zero tilt.
- **Semi-transparent Cliff Blending**: Softly blends steep foreground-to-background depth jumps into the occluded surface behind them, eliminating harsh stretched edges.
- **Fast Mobile-Friendly Performance**: Uses 4x4 empty-space skipping and smoothed mouse/gyroscope tracking (with discontinuity guards against cursor teleports or sensor pauses) for 60+ FPS rendering even on mobile devices.

### 2. Interactive Jiggle Physics (Enhanced in v5.0):

![ezgif-7-39734d119569](https://user-images.githubusercontent.com/11514317/134775124-3ceb0bc6-a425-47c9-8219-5fb181767ade.gif)
![ezgif-5-7d7de6bb4a51](https://user-images.githubusercontent.com/11514317/144702132-9954f9ad-f43a-41f3-8db9-6eceda3ca156.gif)

Since v5.0, jiggle physics reacts not only to camera tilt and ship breathing motion, but also to **cursor brush-past collisions** and **click-and-drag elastic pulls**, with rest-anchor stability and automatic idle sleep when stationary.

### 3. In-game UI Toggles (Updated in v5.0):

![download](https://user-images.githubusercontent.com/11514317/166011636-9b9a93cc-5786-4983-91a1-963da70ce514.png)

In the in-game Options panel, you can toggle:
- **120 FPS** (PC clients)
- **Kantai3D V5.0** (global on/off)
- **Current CG 3D** (New in v5.0): Displays the ID of the latest loaded ship CG and lets you selectively disable or re-enable 3D for that specific CG with immediate effect. Disabled IDs are remembered locally.

# Supported CGs

1. **[AI-generated 16-bit depth maps (Apple Depth Pro 2)](https://github.com/laplamgor/kantai3d-depth-gen)**
   - Now the primary and recommended source covering virtually every ship CG.
   - Generated automatically using the **Apple Depth Pro 2** model with 16-bit depth precision and automatic jiggle region masks, achieving substantially higher quality than legacy hand-drawn maps.
2. ~~[Custom hand-drawn depth maps](https://github.com/users/laplamgor/projects/3/views/1)~~ (**Deprecated**)
   - Hand-drawn depth maps are no longer actively maintained or needed, as Apple Depth Pro 2 already outperforms manual depth maps across nearly all CGs.

# Installation

Currently, Kantai3D is available on the following platforms:

For PC Chrome users, please check out the [Chrome Extension](https://github.com/laplamgor/kantai3d-chrome-extension).

For PC [poi](https://github.com/poooi/poi) users, please install the [Poi Viewer Plugin](https://github.com/laplamgor/kantai3d-poi-plugin) within the browser plugin manager.

~~For other PC users, you can install it through [KanColle Cache Proxy Patcher](https://github.com/laplamgor/kantai3d-kccp-patcher).~~
~~The KCCP patcher requires [KC Cache Proxy](https://github.com/Tibowl/KCCacheProxy).~~ (discontinued)

For Android users, you can use [GotoBrowser](https://github.com/antest1/GotoBrowser), which is a third-party Kancolle browser app with built-in Kantai3D.

# ~~Contribute your custom depth map~~ (Deprecated)

> **Deprecated:** Manual depth map contributions are no longer accepted or needed. AI-generated 16-bit depth maps powered by **Apple Depth Pro 2** ([kantai3d-depth-gen](https://github.com/laplamgor/kantai3d-depth-gen)) now surpass hand-drawn depth maps in both accuracy and detail.

The [online editor](https://github.com/laplamgor/kantai3d-online-editor) and the [depth maps repository](https://github.com/laplamgor/kantai3d-depth-maps) remain available if you want to preview the v5.0 Perspective 3D shader or experiment with your own non-game CGs for fun.

# Disclaimers
Kantai3D is not an officially approved program. Using it may be against the Terms of Service of DMM.

Kantai3D modifies your local game client (main.js) to achieve the visual effects, but does not modify any in-game API requests and responses. It does not affect your normal gameplay or game balance. 

Please use it at your own risk. 


This mod alone does not include any data from the original game. Legacy archived custom maps are hand-drawn, while AI-generated depth maps are not stored in the open-source repositories due to potential copyright issues.

If you have any questions or queries, please contact me at laplamgor@gmail.com
