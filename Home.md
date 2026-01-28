# Magic Bundle Nodes

### Compatible with Blender 4.5 and 5

Blender 5 introduced Bundle nodes, which helps a lot to organizing our node trees. The only problem is to set them up. It is a real pain to connect each socket one by one.

MBN will do it for you with just one click, saving a lot of time to spend in create instead of set up things. Use Inputs or Outputs, or just create Panels in Group Input from selected nodes automatically. It also has same workflow as "Parent Object" in Blender: Select desired nodes, and select already created Combine node to use both its Panel and itself. Or select instead a Separate node to use its Panel, its Combine node and itself. You can enable/disable and rename each input separately, and auto separate Vector inputs. Auto separate Vector allows to enable/disable and rename each channel separately. It will create a new Combine XYZ node, connect it to the input and add it to the batch list.

## From Inputs
### Ctrl+R - Shift+R
All unconnected inputs will be connected to Group Input or to Object Modifier inside a new Panel, and set up a new Combine and Separate Bundle with them. In case of inputs with Curves and Drivers, MBN will create and update them conveniently, so you don't have to worry about them.

## Without Bundles
### OSKey+R - OSKey+Shift+R
Same functionality without Bundle nodes. It will add a new Panel and add unconnected inputs to it. 

NOTE: Blender 4.5 only has this setting (Bundle nodes are available from 5.0), and the Hotkeys are Ctrl+R and Shift+R.

## From Outputs
### Ctrl+Shift+R
All outputs will be connected to a new Combine Bundle node, and its output to a new Separate Bundle node.

## Settings
- **Add all inputs**: Some nodes will show inputs and hide others based on its settings. By default only active inputs will be processed, enabled will add both active and inactive inputs to the Bundle.

- **Add Texture Vector inputs**: By default Vector inputs are skipped, enabled will add them too.

- **Only connected outputs**: Set up a new Combine and Separate Bundle only with already connected outputs. 

- **Add all outputs**: Some nodes will show outputs and hide others based on its settings. By default only active outputs will be processed, enabled will add both active and inactive outputs to the Bundle.

- **Enable uppercase Panel names**: By default Panel names will use uppercase, disabled it will use it as it is.

- **Use Frame's name**: When selected nodes are inside a Frame node, it will use its name for the new Panel. (In case of multiple frames, first one will be selected)

- **Enable recursive groups**: EXPERIMENTAL! When a selected node is a group, MBN will disable all suitable inputs and add a Bundle one. It will connect the new Bundle node to it, and inside the group it will replace all links at once. It will preserve both keyframes and drivers, and it will fix old inputs if they exist.



# Links
[Changelog](https://github.com/OlyDJ/Magic-Bundle-Nodes/wiki/Changelog)