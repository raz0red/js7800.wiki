## Table of Contents

- [Structure](#structure)
  - [Root](#root)
  - [Folders](#folders)
  - [Files](#files)

### Structure

#### <a name="root"></a>Document Root

TODO

##### Fields

Field Name | Type | Required | Description
---|:---:|---|---
pathPrefix | `string` | No | TODO 
folders | `array` | No | TODO 
files | `array` | No | TODO 

Example:

```json
{
    "pathPrefix": "https://raz0red.github.io/js7800/roms",
    "folders": [],
    "files": []
}
```

#### <a name="foldersObject"></a>Folders Object

##### Fields

Field Name | Type | Required | Description
---|:---:|---|---
name | `string` | Yes | TODO 
path | `string` | Yes | TODO 

Example

```json
{
    "folders": [
        {
            "name": "Homebrew (Released)",
            "path": "https://raz0red.github.io/js7800/roms/romlist-homebrew-released.json"
        }
    ]
}
```

