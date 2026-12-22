# LUMIERE3D STUDIO
================
A browser-based 3D store and building planner with floorplan import, Feng Shui guidance and visitor traffic simulation.

Live site: 
<img width="954" height="465" alt="image" src="https://github.com/user-attachments/assets/56a20cdc-7336-4a2f-b55c-055afefe0ccb" />

CONTENTS
--------
 1. Getting started
 2. Screen layout and top bar
 3. Menus
 4. Build tab
 5. Floorplan import
 6. Editing objects
 7. Style and walls
 8. Feng Shui tab
 9. Traffic tab
10. Saving and exporting
11. Shortcuts
12. Limitations


1. GETTING STARTED
------------------
Open the live site, or open index.html in a modern browser.
An internet connection is needed to load the 3D library (Three.js).


2. SCREEN LAYOUT AND TOP BAR
----------------------------
- Design name: click to rename (default "Untitled-store-design").
- Star: mark the design as a favourite.
- Arrows: undo and redo.
- Centre: 3D Model/2D Plan. Right: Build, Feng Shui and Traffic tabs.

3. MENUS
--------
File: import floorplan, save, save a copy, export or import design JSON, open saved designs, download PNG, export traffic JSON.

Edit: undo, redo, rotate, duplicate, delete, deselect.

Insert: add any object by category.

Design: colour themes (Warm Modern, Soft Beige, Modern Gray, Walnut).

View: show all floors, exploded view, isometric view.

Feng Shui: overlay, auto-align, undo auto-align.

Traffic: run/pause, reset.

Help: about.

4. BUILD TAB
------------
4.1 Building type
Templates: Grocery store, Hotel, Car park, Department store, Fashion retail, Electronics store, Bookstore, Cafe, Custom building.
"Zone names" lets you rename the active floor's destination.

<img width="949" height="469" alt="image" src="https://github.com/user-attachments/assets/26bccc30-fd5e-4328-b247-51d5cfad0f4d" />


4.2 Floors
Set 1 to 100 floors, show all floors, or use the exploded view.
<img width="940" height="422" alt="image" src="https://github.com/user-attachments/assets/4b4b14d1-7a9d-459c-b287-147544c60e2f" />


4.3 Entrances and windows
Add entrances, and add or remove windows.

4.4 Add furniture
Categories:
- Seating: sofa, armchair, chair, office chair, stool, bench, ottoman
- Tables: table, desk, coffee table, side table
- Storage: shelf, cabinet, wardrobe, dresser, TV stand
- Store: counter, clothing rack, mannequin, aisle shelf, display case, fitting room, digital screen, fridge
- Bedroom: bed
- Kitchen & bath: stove, sink, toilet, bathtub
- Decor: lamp, plant, rug, mirror, room divider
- Building: parking bay, stairs and other building items

You can also describe an object, e.g. "a walnut sofa, 2m wide, sage cushions", then click Create.

5. FLOORPLAN IMPORT
-------------------
Upload a PNG, JPG or WebP floorplan. The app detects walls and furniture and rebuilds them on the active floor.
<img width="1080" height="1791" alt="image" src="https://github.com/user-attachments/assets/23551092-6a61-4e9d-9d4c-b982d3e0c438" />

In the check window you can set the building width, include outdoor decks, untick or rename items, drag a box to add a missed item, and add entrances or windows.

Optional "Improve with AI": uses your own OpenAI or Claude API key. The image is sent to that provider and uses your credit. The key is not saved.

6. EDITING OBJECTS
------------------
Click an object to see its specs. Drag it to move it. Use Move, Rotate, Duplicate or Delete.

7. STYLE AND WALLS
------------------
Choose a preset, floor colour, wall colour and pattern (solid, stripes, wood slats, brick, border).

Individual walls (front, back, left, right) also support a text banner or an uploaded image, with colour, opacity, repeat and reset.

8. FENG SHUI TAB
----------------
Show the Bagua overlay, set north (0-359 degrees), auto-align, and view the score and issues.
This is traditional guidance, not a guarantee of results.

9. TRAFFIC TAB
--------------
Run, evacuate or reset a simulation. Settings: visitors (10-200), speed (0.5x-6x), heatmap, hotspot markers, paths near contacts, visitor profile and random seed.

Evacuation settings include people per floor, exit flow rate, occupancy comparison and lift use.

10. SAVING AND EXPORTING
------------------------
- Save design: stored in this browser only.
- Export/import design JSON: move a design between devices.
- Download PNG: picture of the model.
- Export traffic JSON or CSV: simulation results.

11. SHORTCUTS
-------------
Ctrl+Z (Cmd+Z)   Undo
Ctrl+Y (Cmd+Y)   Redo
Ctrl+Shift+Z     Redo
Esc              Clear selection / close the floorplan window

12. LIMITATIONS
---------------
- The traffic and evacuation model is illustrative. It is not a certified safety or capacity assessment.
- Floorplan detection can make mistakes, so check the result.
- Saved designs do not sync between browsers or devices.
