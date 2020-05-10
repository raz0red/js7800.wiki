This page contains detailed information regarding the structure of a "cartridge list" document.

## Table of Contents

- [Document Root](#rootObject)
- [Folder](#folderObject)
- [File](#fileObject)

#### <a name="rootObject"></a>Document Root

The "document root" is the top level of a particular cartridge list document. 
It contains lists of folders and/or files.

##### Fields

Field Name | Type | Required | Description
:---:|:---:|:---:|---
pathPrefix | `url` | No | The path prefix is the `url` prefix that will prepended to each of the file and/or folder URLs found in the document that are not fully qualified URLs. 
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
recursive, allowing infinite levels of nesting, JS7800 only supports a single folder depth currently.

##### Fields

Field Name | Type | Required | Description
:---:|:---:|:---:|---
name | `string` | Yes | The name of the folder (will be displayed in the JS7800 cartridge drop-down menu)
path | `url` | No | A URL to an external "cartridge list" document containing the contents of this folder. If the URL specified is a relative URL and a `pathPrefix` has been defined in the [Document Root](#rootObject), the `pathPrefix` will be prepended to the URL. If the URL is relative, and a `pathPrefix` has not been defined, the URL of the root document itself will be prepended to the relative URL.
children |  [Document Root](#rootObject) | No | The contents of this folder defined within this document.  

It is important to note that each folder must have a `path` or `children` field defined, but not both.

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
:---:|:---:|:---:|---
name | `string` | Yes | The name of the cartridge (will be displayed in the JS7800 cartridge drop-down menu)
path | `url` | No | A URL to an Atari 7800 cartridge ROM. If the URL specified is a relative URL and a `pathPrefix` has been defined in the [Document Root](#rootObject), the `pathPrefix` will be prepended to the URL. If the URL is relative, and a `pathPrefix` has not been defined, the URL of the root document itself will be prepended to the relative URL.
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

