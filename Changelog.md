# v1.3.0

- Geometry, Shader, and Compositing nodes fully supported (fixed some bugs).
- "Use only 1 panel" removed! Now, if you want to add sockets to an existing panel, select your desired nodes, select the Combine Bundle node you want to add sockets to, and process them (same workflow as “parenting” two objects in Blender). If the last selected node is a Separate Bundle node, it will do the same, but using that Separate node (instead of creating another one).
- "Enable inputs options" removed. Now, for "Inputs Options", use SHIFT+R; otherwise, use CTRL+R. This fixes both Blender crashes with "undo" actions and issues when more than one Node Editor window is visible.
- Moved: the "Inputs Options" panel to the operator itself. When enabled, the Input Options panel will appear in a pop-up when processing nodes.
- Added: "Auto Separate Vector inputs" to Inputs Options. When an input is a Vector or Rotation type, a switch will appear near the Input Name box to enable/disable "Auto Separate Vector". When enabled, all channels will appear, and you can disable or rename them as well.
- "Custom Panel name" option removed. Since you can rename it in the "Input Options" panel, now, if "Use Frame Name" is disabled, it automatically switches to "Custom Panel name". This basically allows custom panel names when processing inputs "without options".
- "From Outputs" hotkey changed to CTRL+SHIFT+R.
- "Only to Group" hotkeys changed to OSKEY+R, and OSKEY+SHIFT+R for "Inputs Options".
- A lot of code improvements. Some parts were recoded from scratch.


# v1.2.0

- Added: Blender 4.5+ compatibility. Recursive Groups and Use Outputs are not available.
- Added: "Create Panel from inputs". It only creates panels and sockets, without Bundle nodes (in Blender 4, this is the only button and it has CTRL+R assigned).
- Shortcut changes:
	- CTRL+R = Create Bundle from inputs (Blender 5) / Create Panel from inputs (Blender 4.5)
	- CTRL+SHIFT+R = Enable/Disable the "Only 1 Panel" setting (check the wiki documentation → “How to use this add-on” section to speed up your workflow).
	- SHIFT+ALT+R = Create Panel from inputs (Blender 5 only)
	- CTRL+ALT+R = Create Bundle from outputs (Blender 5 only)
- "Recursive Groups" now creates a new panel with the bundle input inside (this way, drivers and keyframes will not be incorrect).
- Removed: warning at Blender startup regarding Node Editor windows.
- Settings, Shortcuts, and Documentation panels moved to a new panel.


# v1.1.1

- Fixed: an input name error when "Enable options" is disabled.
- Fixed: an error when drivers or keyframes are present on a node.


# v1.1.0

- EXPERIMENTAL!!! Added "Enable inputs options". Enabled, when you select any node/s, there will be a list with them. When you select (on the list) one, it will show all its relevant inputs. There you can disable and change their names. There are some known issues: - Only works if there is just 1 Node Editor window. - Undo actions may cause a Blender crash.


# v1.0.0

- Initial release.
