### v1.2.0

- Added Blender 4.5+ compatibility. Recursive Groups and Use Outputs are not available.
- Added "Create Panel from inputs". Only creates panels and sockets, without Bundle nodes (On Blender 4, this is the only button and it has CTRL+R assigned).
- Shortcuts changes. 
	- CTRL+R = Create Bundle from inputs (Blender 5) / Create Panel from inputs (Blender 4.5) 
	- CTRL+SHIFT+R = Enable/Disable "Only 1 Panel" setting (check the wiki documentation -> How to use this add-on" section to speed up your workflow).
	- SHIFT+ALT+R = Create Panel from inputs (Only Blender 5)
	- CTRL+ALT+R = Create Bundle from outputs (Only Blender 5)
- "Recursive Groups" now creates a new panel with the bundle input inside (This way, drivers and keyframes will not be wrong).
- Removed Warning at Blender Startup regarding Node Editor Windows.
- Settings, Shortcuts and Documentation panels moved to a new panel.


### v1.1.1

- Fixed input name error if "Enable options" is disabled.
- Fixed error if drivers or keyframes are present on a node.


### v1.1.0

- EXPERIMENTAL!!!	Added "Enable inputs options". Enabled, when you select any node/s, there will be a list with them. When you select (on the list) one, it will show all its relevant inputs. There you can disable and change their names. There are some known issues: - Only works if there is just 1 Node Editor window. - Undo actions may cause a Blender crash.


### v1.0.0

- Initial release.
