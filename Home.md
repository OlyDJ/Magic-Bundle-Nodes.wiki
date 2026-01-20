# Magic Bundle Nodes

### Compatible with Blender 4.5+

Blender 5 introduced Bundle nodes, which helps a lot to organizing our node trees. 

The only problem is to set them up. It is a real pain to connect each socket one by one.

MBN will do it for you with just one click, saving a lot of time to spend in create instead of set up things. Use Inputs (Ctrl+R), Only Panels (Alt+Shift+R) or Outputs (Ctrl+Alt+R) from selected nodes automatically. "Use only 1 panel" option is really useful, and you can enable/disable it by pressing Ctrl+Shift+R.

## From Inputs
From Inputs
All unconnected inputs will be connected to Group Input or to Object Modifier inside a new Panel, and set up a new Combine and Separate Bundle with them. In case of inputs with Curves and Drivers, MBN will create and update them conveniently, so you don't have to worry about them.

### Settings
- **Add all inputs**: Some nodes will show inputs and hide others based on its settings. By default only active inputs will be processed, enabled will add both active and inactive inputs to the Bundle.

- **Add Texture Vector inputs**: By default Vector inputs are skipped, enabled will add them too.

- **Use only 1 panel**: By default a new Panel will be added each time, enabled it will use the first one it creates. It has Ctrl+Shift+R assigned as Hotkey, to enable/disable it conveniently.

- **Enable uppercase Panel names**: By default Panel names will use uppercase, disabled it will use it as it is.

- **Use Frame's name**: When selected nodes are inside a Frame node, it will use its name for the new Panel. (In case of multiple frames, first one will be selected)

- **Enable custom names**: Set the name for new Bundle nodes and Panels. This is mandatory over Use Frame's name setting.

- **Enable input options**: Enabled, a new MBN Panel with a list of your selected nodes will appear. Select (in the list) any node to show its inputs. You can rename and skip any input individually. The list is updated through mouse events (just move it over any panel).

- **Enable recursive groups**: EXPERIMENTAL! When a selected node is a group, MBN will disable all suitable inputs and add a Bundle one. It will connect the new Bundle node to it, and inside the group it will replace all links at once. It will preserve both keyframes and drivers, and it will fix old inputs if they exist.

**Note** that _"Enable input options"_ has at least 2 limitations:
Only works with 1 Node Editor window visible.
Undo actions may cause Blender to crash

## From Outputs
All outputs will be connected to a new Combine Bundle node, and its output to a new Separate Bundle node.

- **Only connected outputs**: Set up a new Combine and Separate Bundle only with already connected outputs. 

- **Add all outputs**: Some nodes will show outputs and hide others based on its settings. By default only active outputs will be processed, enabled will add both active and inactive outputs to the Bundle.


# Links
[Changelog](https://github.com/OlyDJ/Magic-Bundle-Nodes/wiki/Changelog)