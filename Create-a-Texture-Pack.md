This guide explains how to quickly and easily create a texture pack using the DolphinTextureExtraction tool and AI.
If you follow these steps, you can create a texture pack within a few minutes.

## Required Software
* [DolphinTextureExtraction tool](https://github.com/Venomalia/DolphinTextureExtraction-tool/releases)
* [ChaiNNer](https://github.com/chaiNNer-org/chaiNNer/releases)

## 1. Dumping Textures

### Dumping textures with the DolphinTextureExtraction tool
Start the [DolphinTextureExtraction tool](https://github.com/Venomalia/DolphinTextureExtraction-tool/releases) and press `1` to create a texture pack for, drop the iso or rvz file into the tool and press enter.
We use standard settings of the tool, just press enter until the tool starts dumping the textures, then we just have to wait until the process is complete
![grafik](https://github.com/Venomalia/DolphinTextureExtraction-tool/assets/87765258/780a9c9c-b66e-4139-af5e-524f4665f907)

As soon as the tool is finished, we will find all the textures that the tool has found in the output folder.  
![grafik](https://github.com/Venomalia/DolphinTextureExtraction-tool/assets/87765258/f130043c-0974-4b3c-8bbe-484929b59f32)

### Manual dumping textures with dolphin (optional)
Games that cannot currently be dumped by DIT-Tool can be dumped with Dolphin, for this you have to go to `Options` -> `Graphic Options` -> `Advanced` -> and `Enable` texture dumping & `Dump base Textures`. All textures encountered in game are stored in dolphins texture dump folder.
As long as texture dumping is enabled, all textures you encounter in the game will be saved in dolphin's texture dump folder, located at `File` -> `Open User Folder`.

## 2. Upscaling
### Instalation of ChaiNNer
Download the latest release of ChaiNNer from the [releases page](https://github.com/chaiNNer-org/chaiNNer/releases) and run the installer best suited for your system, Start ChaiNNer and click on Manage Dependency in the top right corner and install PyTorch.

### Upscaling with ChaiNNer & HDCube
Now we need a suitable AI model, I recommend to use HDCube 4 Compact which is a fast AI optimized for GameCube and Wii textures.  
Download the model from the [Github page](https://github.com/Venomalia/HDcube/releases) and unpack the zip into the same directory as chaiNNer.

In chaiNNer we can now open one of the HDcube templates we go to `File` ->`open` and select the `4xHDcube 4 Compact Image File Iterator.chn` in `Templates_HDcubeCompact` folder.  
Then we just have to select our folder with the dumped textures in the `Load Images` note and in `Save Image` note a folder where we want to save our finished textures. Now we can click on the green play button and wait until ChaiNNer has processed all the textures.

![grafik](https://github.com/Venomalia/DolphinTextureExtraction-tool/assets/87765258/3517e3c2-f084-45d6-8975-251c5de5bb87)

## 3. Testing
### Integrate the texture pack into dolphin.
Now, we need to ensure that Dolphin can locate the textures. We'll move the texture pack into the Dolphin Load/Textures folder. To navigate there, 

Open Dolphin and click on `File` -> `Open User Folder` and Navigate to the `Load` -> `Textures` directory.  
Move your texture pack into this directory and copy the `_GameID` folder from the output directory of the DTE tool.

### Test your texture pack.
Now it's time to test the pack. Ensure that you have `Load Custom Textures` enabled in Dolphin. You can find this option under `Options` -> `Graphic Settings` -> `Advanced`.

|Original textures|Upscaled textures|
|---|---|
|![grafik](https://github.com/Venomalia/DolphinTextureExtraction-tool/assets/87765258/d2a6bf73-d022-4b6c-8e70-a30efa874900)|![grafik](https://github.com/Venomalia/DolphinTextureExtraction-tool/assets/87765258/c5394884-8740-4b2b-8747-e4352637aaa0)
|
