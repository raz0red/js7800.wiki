This page contains a complete end-to-end tutorial that covers the creation and sharing of a "cartridge list".

## Table of Contents

- [Create List](#createList)
- [Share List](#shareList)
- [Default List](#defaultList)

#### <a name="createList"></a>Create Cartridge List

For this tutorial, the following simple "cartridge list" will be used. It contains two top-level folders ("Homebrew Games" and "Homebrew Demos"). Each of these folders contains a single Atari 7800 Cartridge ROM file. 

```json
{
    "folders": [
        {            
            "name": "Homebrew Games",
            "children": {
                "files": [        
                    {
                        "name": "b*nQ",
                        "path": "https://raz0red.github.io/js7800/roms/bonq.a78"                    
                    }
                ]
            }
        },
        {            
            "name": "Homebrew Demos",
            "children": {
                "files": [        
                    {
                        "name": "Multi-Lock On",
                        "path": "https://raz0red.github.io/js7800/roms/Multi-Lock On (20140311).a78"            
                    }
                ]
            }
        }
    ]
}
```

At this point, the document can be saved to an external file with a `.json` extension. For example, this list could be saved to a file named, `my-cartridge-list.json`. Once the file has been created, it can be loaded into JS7800 via the "Select Local File" button, or by dragging and dropping the file onto the JS7800 emulator. 

#### <a name="shareList"></a>Share Cartridge List

Creating a local "cartridge list" file works well, but it is not available to others. Using a service such as [gist](https://gist.github.com/) or [pastebin](https://pastebin.com/) allows a "cartridge list" to be shared easily. 

In this particular case, [pastebin](https://pastebin.com/) will be utilized to share this list. To share the list in [pastebin](https://pastebin.com/), do the following:

* Go to [pastebin](https://pastebin.com/)
* Copy and paste the "cartridge list" defined above into the "New Paste" text box
* Click the "Create New Paste" button
* Enter the captcha
* Once the paste is created, click the "raw" button at the top right of the paste

For example, walking through the previous steps resulted in the following paste: 
https://pastebin.com/raw/BU6yecx8

At this point, the URL can be shared with others. The "cartridge list" can now be loaded into JS7800 via the "Select Remote File" button and providing the paste URL, or by dragging and dropping the paste link above onto the JS7800 emulator.

#### <a name="defaultList"></a>Default Cartridge List

At this point, a "cartridge list" has been created and shared. However, it is a bit cumbersome to press the "Select Remote File" button and paste in the URL each time you load JS7800. 

JS7800 provides the ability to specify the default "cartridge list" as a request parameter. In the following example, the 
[pastebin](https://pastebin.com/) paste that was created earlier is set as the default "cartridge list" via the `cartlist` request parameter.

https://raz0red.github.io/js7800/?cartlist=https://pastebin.com/raw/BU6yecx8

Navigating to the URL above will result in the "cartridge list" created in step one to be displayed by default in the cartridge drop-down menu.

Using a service like [git.io](https://git.io/) can significantly reduce the length of the URL.

To use [git.io](https://git.io/), perform the following steps:
* Go to [git.io](https://git.io/)
* Paste the JS7800 URL with request parameter(s) into the  "URL to shorten..." field
* Press the "Shorten" button

The result of performing the steps above on the previous URL results in the following shortened URL:

https://git.io/JfW1H

At this point, this much smaller URL can be shared with the "cartridge list" defaulting to the custom list created in step one of this tutorial