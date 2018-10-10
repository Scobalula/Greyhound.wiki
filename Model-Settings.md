![Model Settings](https://i.imgur.com/3rNlsdS.png)

This section details the **Model Settings** Menu.

## Model Export Settings
### Use global images folder

Ticking this checkbox will exports all images into a global folder in the xmodels folder instead of with each respective model. This can speed up export times as Greyhound does not write/convert previous written image files.

### Export images with models

Ticking this checkbox will export all that the model/s being export use.

### Export all available LODs

Ticking this checkbox will export all Level of Detail's the model/s being export use, otherwise only the highest quality Level of Detail is used. 

### Export the model hitbox

Ticking this checkbox will export the model/s hitbox/es. This setting is only available for Call of Duty: Black Ops 1.

### Export Image Names

Ticking this checkbox will export image names referenced by exported model/s material/s.

### Export Vertex Colors

Ticking this checkbox will export vertex colors for the model/s being exported. For some games, these may be 0, so it's best to leave them disabled unless you plan on using them. They are only available for .XMODEL_EXPORT, .MA, and .SEMODEL exports.

## Model Export Formats

These are the current formats supported by Greyhound, ticking them will export the model/s as the given format/s:

* .MA (Maya ASCII (Autodesk Maya))
* .OBJ (Wavefront OBJ)
* .MESH.ASCII (XNALara)
* .SMD (Valve StudioMDL)
* .XMODEL_EXPORT (Call of Duty Mod Tools)
* .SEModel (Open Source Model Format (Plugin for Maya available [here](https://github.com/dtzxporter/SETools)))