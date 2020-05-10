## Table of Contents

- [Document Root](#rootObject)
- [Folder](#folderObject)
- [File](#fileObject)

#### <a name="rootObject"></a>Document Root

The "document root" is the top level of a particular cartridge list document. 
It contains the lists of folders and/or files.

##### Fields

Field Name | Type | Required | Description
---|:---:|---|---
pathPrefix | `url` | No | The path prefix is the `url` prefix that will prepended to each of the file and/or folder URLs found in the document that are not already fully qualified URLs. 
folders | `array` | No | An array containing [Folder](#folderObject) objects.
files | `array` | No | An array containing [File](#fileObject) objects.

Example:

```json
{
    "pathPrefix": "https://raz0red.github.io/js7800/roms",
    "folders": [],
    "files": []
}
```

#### <a name="folderObject"></a>Folder Object

The "Folder" object represents a folder in the cartridge list hierarchy. While the cartridge list structure is
recursive, allowing infinite levels of nesting, JS7800 only supports a single depth of folders today.

##### Fields

Field Name | Type | Required | Description
---|:---:|---|---
name | `string` | Yes | TODO 
path | `url` | No | TODO 
children |  [Document Root](#rootObject) | No | TODO 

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

#### <a name="fileObject"></a>File Object

##### Fields

Field Name | Type | Required | Description
---|:---:|---|---
name | `string` | Yes | TODO 
path | `url` | Yes | TODO 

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

