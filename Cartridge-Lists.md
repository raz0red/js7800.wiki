## Table of Contents

- [Structure](#structure)
  - [Root](#rootObject)
  - [Folders](#foldersObject)
  - [Files](#filesObject)

### Structure

#### <a name="rootObject"></a>Document Root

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
path | `string` | No | TODO 
children | `string` | No | TODO 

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

Example with Children

```json
{
    "folders": [
        {            
            "name": "Homebrew (Demos)",
            "children": {
                "pathPrefix": "https://raz0red.github.io/js7800/roms",
                "files": [        
                    {
                        "name": "Multi-Lock On",
                        "path": "Multi-Lock On (20140311).a78"            
                    }
                ]
            }
        }
    ]
}
```

#### <a name="filesObject"></a>Files Object

##### Fields

Field Name | Type | Required | Description
---|:---:|---|---
name | `string` | Yes | TODO 
path | `string` | Yes | TODO 

Example

```json
{
    "files": [        
        {
            "name": "b*nQ",
            "path": "https://raz0red.github.io/js7800/roms/bonq.a78"
        }
    ]
}
```

