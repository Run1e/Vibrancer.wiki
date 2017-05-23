### Creating plugins
_Note: the syntax might (probably will) change before v1.0 so if your plugin breaks out of the blue, either come here and reference or contact me and I'll happily take a look at your plugin._


Plugins can connect to PP using the [Component Object Model](https://en.wikipedia.org/wiki/Component_Object_Model).

Plugins can do two things:
- Access objects in PP
- Be alerted when an event happens in PP

Take a look at the [default plugins](https://github.com/Run1e/PowerPlay/tree/master/plugins) in the repo to get a basic understanding of how plugins work in addition to the following wiki.

To have your plugin appear in the Plugin manager and have includes work properly, put it in the plugins folder.

## Connecting

To get the PP COM object used for accessing PP objects do this:
```AutoHotkey
Power := ComObjActive("{40677552-fdbd-444d-a9dd-6dce43b0cd56}")
```

This will give you access to the [Plugin class](https://github.com/Run1e/PowerPlay/blob/master/lib/Class%20Plugin.ahk) and by extension, most of PP.

Lets go over the most important methods in the Plugin class first.

## OnExit(FunctionReference)
Passing a function reference to this methods tells PP to store the function reference and call it when PP exits.
For example:
```AutoHotkey
Power.OnExit(Func("Exit"))
```
would call the function 'Exit' in the plugin script when PP closes.

## Finished()
This method *should* be called at the end of the autoexec section of your plugin.
It tells PP "I'm finished, you can launch the next plugin now". If you don't, PP will launch the next plugin in 800ms anyways to prevent softlocking.

This also means your plugin has a maximum of 800ms to finish their autoexec before the next plugin will also start doing it's changes (if any) to PP.

## Get(Name)
Get any variable/object from the global scope of PP.

If you wanted to close the main PP GUI from your plugin, you could get the Big object (the main GUI object) and call .Close():
```AutoHotkey
Gui := Power.Get("Big")
Gui.Close()
```
Or if you wanted to add a file to the upload queue of PP:
```AutoHotkey
Uploader := Power.Get("Uploader")
Uploader.Upload(file)
```
Notable objects you can access:
```
Big - main gui
Uploader - control uploading/deletion functionality
Tray - Manage the tray menu
Actions - contains a few methods for doing stuff
Hotkey - manage hotkeys
~ few others
```

## Call(Func, Param*)
Calls a function in PP.

For example to disable all keybinds:
```AutoHotkey
Power.Call("Keybinds", false)
```
Or to check for updates:
```AutoHotkey
Power.Call("CheckForUpdates")
```

## TrayAdd(ItemName [, FunctionReference, Icon])
Easily add an item to the tray menu of PP without having to interact with the Tray object.

FunctionReference is what should be called when the menu item is clicked. This can be a function/boundfunc from the plugin or PP, doesn't matter.

The tray items/menus are added in order. The first plugin to add an item will have its item(s) on the top, and the second plugin will have its item(s) under the item(s) of the first plugin. This is one of the reasons controlling load order of plugins is useful since at least I use this method in my default plugins.

___

# Listening to events

Another main feature of Power Plays plugin system is the ability to listen to what happens in the main script.

A few examples:
```
RulesEnable- Game rules enabled
RulesDisable - Game rules disabled
GuiOpen/GuiClose - Gui (BigGUI) open/close
GuiSetTab - Gui tab change
Print - debug ("StdOut")
Keybinds - Keybinds disable/enable
Uploader Upload/Delete/StartQueue/StopQueue/Update/SetStatus etc...
~ more to be added ~
```

## Listening

To listen to an even you have to include the [EventListener class](https://github.com/Run1e/PowerPlay/blob/master/plugins/pluginlib/EventListener.ahk)
```AutoHotkey
#Include %A_ScriptDir%
#Include pluginlib\EventListener.ahk
```

Then, after getting the COM object of PP you create a new EventListener and pass it the COM object:
```AutoHotkey
Listener := new EventListener(Power)
```

Now you can call Listen and StopListen. Let's listen for when the Gui opens:
```AutoHotkey
Listener.Listen("GuiOpen", Func("OnGuiOpen"))
```
Now when the GUI in PP is opened, it will run the function 'OnGuiOpen' in the plugin script. If you later don't want to receive that event, simply call StopListen and pass it "GuiOpen".

## Stopping PP execution

You can also make PP abort its execution by passing true as the third parameter in .Listen().

Lets say we wanted to upload to somewhere else than imgur, we could do this:
```AutoHotkey
Listener.Listen("UploadUpload", Func("MyUploadFunc"), true)
return

MyUploadFunc(File) {
	; your code here for uploading to another website
	; add upload link to PPs images file
	; add the image to the PP gui
	; etcetcetc
}
```
In the above example, PP would never upload the image, but the plugin would get the message that the user tried to, and which file.