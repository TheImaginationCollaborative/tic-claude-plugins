# Common jobs, in order

## A new site plan
1. open_blank_drawing, or confirm the user wants the drawing in front.
2. Ask the scale; drawing_settings scale.
3. If the job has a site, georeference it there: drawing_settings georeference with the site's address or position and no epsg, so the usual grid for that place is used. Say which grid was used.
4. Ask whether the site needs a grid. If yes, draw or place the main items first, then suite_jobs grid_overlay so the grid covers them.
5. Draw the boundary on its own layer if the user gives one.

## A base map under the site
1. The drawing must be georeferenced. Lay a Geoimage over the site (drawing_settings geoimage), or give the area as x, y, width and depth.
2. suite_jobs trace_site. TIC's server reads a base map of roads, paths, lawns, buildings and trees, and the suite draws them on a Base Map layer with Vectorworks' own site objects: streets as Roadway (Poly), junctions and roundabouts as Roadway (Custom Curb) with curved kerbs, paths and car parks as Hardscape, lawns as Landscape Area, buildings as Massing Models, trees as Existing Trees. Where the base map has no trees, TIC's server finds them on the satellite photo. Undo may take two presses: the lawns are redrawn in a step of their own. Tell the user the credits line it adds is there for the data licences.
3. Trees still missing: look at the aerial, and send the ones you can see as trees [[x, y, canopy m], ...] with only [trees]. Say the species is not known.
4. Run it again on the same layer only with the user's yes, as replace true: it takes out what is on that layer first.

## A building from plans, photos or a brief
1. Read `check-against-source.md`. Make the source list from every page and image; ask about every gap.
2. Ask the scale and whether to georeference; set the layers and their floor levels.
3. Read the Vectorworks help for each object before its first use: `suite_jobs vw_help`.
4. Draw in this order, checking each against the source list by number and by eye before the next: walls, floors, openings, roof, decks and stairs, posts and footings.
5. Make the plan, every elevation and the sections as viewports; look at each next to its source page.
6. Go down the whole source list, pass or fail, and show it before saying it is done.

## A fence line with gates
1. place a Fence Run along the points.
2. place each Fence Gate on the run at its start point, with its width as length.
3. read_drawing fields on Fence Gate before marking an exit, then change the gate.
4. look to check.

## Tents, amenities, generators, food trucks
1. read_drawing fields on the kind for its settings and choices.
2. place each one with the fields the user gave.
3. If Place says the choices load when the palette shows the object, it is placed and selected: set those fields next with the change tools on the name it gave.

## Reports and counts
1. suite_jobs refresh, scope all.
2. Say which reports and where the files go; wait for a yes.
3. suite_jobs reports with the names, or all, and the outputs asked for.
4. Tell the user what each report said, including why any wrote nothing.

## Grid sheets
1. suite_jobs grid_overlay if there is no grid.
2. suite_jobs create_grid_sheet with paper, orientation, scale and title; the frame box appears.
3. Ask whether to move it; then suite_jobs create_grid_sheet again with nothing.
4. suite_jobs update_sheets after later changes.
5. look at the sheet.

## The Event Brief
suite_jobs event_brief saves a blank brief to Downloads or the folder used last, for the organiser to fill in. Say so first.

To import a filled brief from Downloads: suite_jobs import_event_brief with file (its name in Downloads, or last for the newest). The first run imports nothing and says what it will lay and replace. Say that to the customer, wait for yes, then run it again with go true. Add site when the brief has more than one site. One Undo takes the import back.

## Import a file into the drawing
suite_jobs import_file with file: its full path on the customer's computer, or its name in Downloads. It imports DXF, DWG, IFC, OBJ, 3DS, IGES, SAT, Parasolid (x_t), SketchUp, PNG, JPG and TIF with no box. Revit, shapefile, PDF and anything else are imported in Vectorworks: File > Import.

A DXF or DWG on a georeferenced drawing lands on its real-world position, its numbers read in the drawing's coordinate system. Say which system that is before importing, as a file drawn in another system lands in the wrong place. A file with no real-world numbers stays where it was drawn.

For an OBJ ask what one unit in the file is and pass units: mm, cm, m, in or ft. For an image pass x, y for its centre.

Check the size first. Run import_file with check true: it imports nothing. For a DXF or OBJ it reads the file's own width and depth; for a SketchUp file it reads the units the file is set to; for any other kind it says the size cannot be read yet. Put what it says to the customer and ask whether it is right for what the file is: a stadium 130 millimetres wide was drawn in the wrong units.

After any import the answer gives the size it came in at. Say it to the customer and ask the same question. A wrong size means the file was drawn at that size: Modify > Scale Objects in Vectorworks puts it right. One Edit > Undo takes a picture import back; Undo does not take a DXF or DWG import back, and for any other kind it is not proven, so save the drawing first.

A file of 5 MB or more answers first with its megabytes and imports nothing. Tell the customer it can take from a few minutes to over half an hour and Vectorworks will not answer until it is done, wait for yes, then run it again with go true.

## The Event Brief from the portal
To take the client's brief straight off the TIC client portal: suite_jobs sync_event_brief. With no event it lists the events this licence can sync; then run it with event. It answers the same way as the import: say what it will change, wait for yes, run again with go true. It also links the drawing to that event and site, and its answer says so. A drawing already linked to another event is left as it is, and the answer names that event: tell the user.

## The Drawing Audit and Publish
suite_jobs audit and suite_jobs publish both answer first with words for the customer. Say them word for word, wait for yes, then run again with go true. Publish needs reports run with html true first.

The audit is kept on the customer's portal. The audit_report answer starts with a line to say to the customer: where the audit is kept. Say it, with its address. A drawing linked to an event keeps its audits with that event, on the event's Drawing Audit tab; a drawing with no link keeps them under Drawing Audits. To link a drawing, run sync_event_brief first. Each run is kept with its date and who ran it, and two runs of one drawing can be compared on the portal. An audit is only ever run here, on the drawing open in Vectorworks: the portal has no way to run one. If the answer has no such line, the customer's plan has no portal: give the report and say nothing about a portal.
