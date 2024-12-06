# Custom mesh creation


:exclamation: **You have to know modeling basics and how to use Blender to continue**


- Grab a .blend file [here](https://github.com/HAHAYOUDEAD/Personality/tree/main/Blender)
- Add your mesh, transfer weights from the one included
- If you want vanilla clothes working with your mesh, make hands and arms into separate meshes and add `-GLOVE` suffix to hands mesh name(s) and `-SLEEVE` to arms, to enable gloves and sleeves respectively
- Export into [provided](https://github.com/HAHAYOUDEAD/Personality/blob/main/Unity/PersonalityCustomModelTemplate.zip) Unity project
- Make a new prefab and replace the one in Assets(name should be the same), assign `custom` bundle group
- Build the bundle(RMB in asset explorer>Build AssetBundles) and place it in `.../Mods/personality`
- In Personality mod settings, choose Custom override outfit

> Any textures you use can be later replaced by placing .png textures with the same names in `.../Mods/personality/customTextures`