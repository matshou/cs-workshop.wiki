Restoring Cities Skylines assets can be a very difficult and time consuming task at times so I've compiled a short guide to help you out. Here you can find all the documentation necessary to understand my process of restoring existing assets found in the Steam workshop.

## Downloading Assets
--------------------
1. Subscribe to the assets you wish to restore on the Steam workshop page.
2. Make sure the assets were successfully downloaded to your computer as sometimes Steam doesn't quite do this right. The location of the files should be under the following path relative to the Steam installation directory: `\Steam\steamapps\workshop\content\255710\`. If you are finding it difficult to find them, look for the most recently modified folder which should be your asset directory.
3. Launch the game and make sure the assets are enabled through Content Manager.

## Exporting Resources
--------------------
1. Ensure that you have the latest version of [ModTools](https://steamcommunity.com/sharedfiles/filedetails/?id=450877484).
2. Go in Asset Editor and load the first asset you want to work on.
3. Enter "Scene Explorer" by pressing `CTRL + E` key combination and navigate to `Tool Controller -> ToolController`, find `m_prevPrefabInfo` and click `Full dump` button to export all available asset resources (models and textures).
4. Navigate to `..\AppData\Local\Colossal Order\Cities_Skylines\Addons\Import\` and copy the exported resources to your dedicated project directory.

## Processing Models
--------------------
We are going to use Blender to process 3D model we exported from the game but you can use any program that you are accustomed to as long as you can find a way to apply the same procedures.

- Open Blender and import the model files (main and LOD) which should be Wavefront objects that we just exported. Import them one by one through `File -> Import -> Wavefront (.obj)` so they end up as separate objects in the scene.
- Rename the object and belonging mesh to project standards if needed.

### Transform Object

- Make sure the object location is at the center of the scene by reading the `Location` information in the `Transform` section of the right hand panel (N to open the panel).
- If the `Rotation` information in the `Transform` section has values other 0 you need to apply the objects rotation to it's data with `CTRL + A -> Rotation`. Do this for both the main and LOD object. This will fix the [model texture rotation](https://github.com/yooksi/cs-workshop/issues/3) issue that occurs when the transformation is not applied to model.

### Clean Mesh

We are going to perform basic mesh cleanup by removing double vertices and deleting loose edges and vertices.

- Duplicate the main object and move it to the right or left along the X axis so that it stands right next to the original model. Select the original object, go in `Edit` mode, select all vertices and remove doubles with `W -> Remove Doubles`.

If the model had a lot of double vertices and now looks too smooth and distorted in many places from `Object` mode this is because we removed the normals tied to the duplicate vertices that gave it definition. In order to restore the normals we have to transfer normals data from the duplicate object and apply it to our original object.

- Set `Add Modifier -> Data Transfer -> Face Corner Data -> Topology (Custom Normals)` with `Source Object` set to the duplicate object and apply the modifier. The model should now have a defined surface without duplicate vertices.
- Delete loose edges and vertices with `Mesh -> Clean Up -> Delete Loose`

### Import Textures

1. Go to `UV/Image Editor` and select `Open` button or navigate to `Image -> Open Image`.
2. Select all textures for this object exported by the game and press `Enter`.
3. Go through each imported image in the UV editor and click the `F` button next to the image name to save the image data block even if it has no users. This will make sure that all images remain imported despite not being used by any material.

### Setting Material

Do the following steps (omitting the first one) for both the main and LOD object.

1. Append the template material from the main blend file by navigating to `File -> Append -> <main blend file> -> Material -> <template material>`. The blend filename and material name will depend on the asset type you are working with, search the repository root directory of that type for the blend file.
2. Select template material from the material tab and do `Copy Material` from the special options.
3. Add new material to the object, select it and do `Paste Material` from the special options.
4. Go to `Node Editor` and change the `Image Texture` node's image to your assets diffuse texture.
5. Rename the material to match the following standard: `<asset file name> (Main/LOD)`.

### Exporting UV

1. Open `3D Viewport` and `UV/Image Editor` editor side by side.
2. In 3D viewport enter `Edit Mode` and select all vertices.
3. In `UV/Image Editor` navigate to `UVs -> Export UV Layout`.

## Processing Textures
--------------------
We are going to use Gimp to process texture maps we exported from the game but you can use any program that you are accustomed to as long as you can find a way to apply the same procedures.

### Creating Projects

1. Copy texture project file templates for you asset type to asset root directory and rename it to match the asset root directory name with appropriate suffix for LOD project files. Do this for both main and LOD version of the template.
2. Import the following texture maps for main project file under the layer in brackets:

    * **Alpha** (`alpha`)
    * **Illumination** (`illumination`)
    * **Normal** (`normal`)
    * **Color** (`color`)
    * **Specular** (`specular-2`)
    * **Diffuse** (`diffuse-2`)

3. Import diffuse texture map for LOD project file under the layer name *"texture"*.
4. Use `Alignment Tool` to align each texture map layer to the center relative to image.
5. Save both XCF project files with better compression (`File -> Save As`).

### Creating UV Masks

1. Export UV layout as an image (as described in [Exporting UV](https://github.com/yooksi/cs-workshop/wiki/Restoration-Guide#exporting-uv) section) then import it in your texture project.
2. Use "Select by Color Tool" to select the alpha section of the UV layout (make sure the threshold under `Tool Options` is set to 0 or 1), invert the selection, expand the selection by 1 pixel and save it (`Select -> Save to Channel`) under a channel called "UV Layout". The reason we are expanding the selection is so we make sure that textures will not be cut-off at some parts since model object UV islands sometimes expand slightly past the UV layout border.
3. Use the expanded UV layout as a layer mask for diffuse and specular texture layer group (and other available texture maps if needed). This will reduce file size as redundant texture parts are hidden away. It will also allow us to see what is actually part of the final texture and help us work with it.

If you need to select specific parts of the texture select UV Layout channel and intersect parts you want to work on using a selection tool of your choice (rectangle, ellipse, free select etc). To intersect with the current selection you can use the key combination `SHIFT + CTRL` when working with the tool or manually switch the mode under `Tool Options` as shown below.

### Cleaning Textures

Due to Unity compression standard exported textures often suffer from [compression artifacts](https://forum.paradoxplaza.com/forum/index.php?threads/asset-editor-some-more-nasty-stuff.876674/#post-19808386) so we have to manually clean them before using them to create new assets.

Before cleaning textures it's important to understand how each texture map type works in Cities Skylines. Read [Texturing & Asset Creation 101](https://steamcommunity.com/sharedfiles/filedetails/?id=500036497) guide for more information on texture maps for different asset types.

After that we just carefully inspect each texture map searching for compression artifacts and other color/shape distortions.
