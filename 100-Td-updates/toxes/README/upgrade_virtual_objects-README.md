# upgrade_virtual_objects

Swaps old virtual objects (null COMPs) in an older patch for the current ones (containers).

## How to use

1. Save a copy of your project.
2. Drag `upgrade_virtual_objects` into the network that holds your virtual objects.
3. Press **Check**. It lists what will change and changes nothing.
4. Press **Upgrade**. Then check your patch and delete the upgrader.
5. Replace `virtual_object_viewer` by hand with the new tox.

## What is carried over

Name, all settings (values, expressions and binds), position in the network, and wires. Because the name stays the same, references such as `op('virtual_object1')` keep working.

## What is not

Check and Upgrade report these:

- values on the old object's **Xform** page
- 3D parent wires (top or bottom of the node)
- parameters you added yourself

Changes you made inside the old component are also lost, and are not reported.

## Safety

With **Keep Old Versions** on, each old object is first saved as a tox in `Backup_virtual_objects/` beside your project.
