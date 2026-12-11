## Folders and saving
Download the complete 'Td_updates#' folder when starting a project.
Keep the .toe and the toxes folder together.

Put both in one project folder with a name of your choice. This makes transferring between computers later easy. 

Once in place:
- .toe project file - **rename however you like**
- .tox files and their READMEs inside 'toxes' folder - **do not rename**

Note: Touchdesigner does not autosave. Use Cmd+S / Ctrl+S often to create backups. Touchdesigner organises them automatically for you.
#### Why?
.tox files are updated over time and if they stay inside the folder next to your project, they are replaced easily with updates. Download the updated toxes separately when necessary and replace them in the 'toxes' folder inside your created project folder.
Toxes are built dynamically in the way that your settings in the components are saved and not changed when you update to a new .tox file.

## In this example

- **360 navigator:** `lab_simulator` (or `CALC_direction_3d` with a sensor) gives a turning body, `nav360` looks around with it and feeds the wall and floor projections.
- **Virtual object viewer:** the room with those projections on it. Try the view tabs, **Projection** and Style **None**. Hidden objects come back with their **Hide** tab.
- **Audio analysis and spatial sound:** switch **Link audio analysis** and **Active** on in `Ambisonics_sound_ctrl` to hear the analysed music from the moving object. `virtual_object1` grows with the low notes.
- **Spatial paths:** `path_recorder` records a route and plays it back; `CALC_xyz_to_uv` shows where the moving object lands, with `circle1` on the floor image and `circle2` in the 360 panorama.
- Sensors, calculations and the multi screen projection work as before. Sensors and cameras need the lab.
- **Notes toggle:** click `notes_toggle` near the start to hide or show every annotation, comment, network box and README note.
