The `import_formatting.json` file is used by the game to determine how to format the texture names of certain textures in certain folders.

You can view the vanilla `import_formatting.json` file [here](https://github.com/NotEmbin/project_template/blob/main/gamedata/assets/fwb/import_formatting.json).

### Basic file structure
Each specific texture or folder you want formatted is their own object, containing options on how to format the texture's name.
```json
{
  "folder/":{
    "prefix":"soupy_",
    "suffix":"",
    "apply_to_sub_directories":true,
    "include_base_in_name":false
  },
  "specific_texture":{
    "prefix":"misc/",
    "suffix":"_of_doom",
    "apply_to_sub_directories":true,
    "include_base_in_name":false
  }
}
```

todo: finish this