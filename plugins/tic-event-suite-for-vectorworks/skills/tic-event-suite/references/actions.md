# Every action, by tool

Generated from the connector's own action table (connector actions file 0.1.100). Each tool's `list` gives the same actions with their exact inputs; this is the index for finding the right one before saying a job cannot be done.

## Draw (`draw`)

| Action | What it takes and does |
|---|---|
| angular_dimension | x, y (m, the corner), x1, y1, x2, y2 (m, a point on each arm), side (inside, the angle under 180 and the default, or outside), radius (m, of the arc; leave out for half the shorter arm) |
| arc | x, y (centre, m), radius (m), start (degrees from east), sweep (degrees, anticlockwise) |
| batch | items [{action, inputs}, ...] (any number, each a Draw action with its own inputs, such as 119 posts each with its own height): one call, each read back; a long list goes in parts of up to 300, one Undo a part. The same shape in regular rows is Edit shapes grid |
| circle | x, y (centre, m), radius (m) |
| combine_into_surface | x, y (m, a point inside an area closed in by drawn lines and shapes): a polygon of that area; the lines stay |
| cone | x, y, z (m, the centre of the base; z leave out for nought), radius (m, of the base), height (m, the tip straight up) |
| diameter_dimension | x, y (m, the circle's centre), radius (m) |
| dimension | x1, y1, x2, y2 (m, the two points measured), direction (horizontal, vertical or aligned, the default), offset (m, how far the dimension line sits from the points; default 1) |
| double_line | x1, y1, x2, y2 (m, the centre line), width (m, between the two lines): two parallel lines |
| extrude_along_path | points [[x, y] or [x, y, z], ...] (m; z rises), smooth (true: a curve through the points; false, the default: straight lines), width, height (m, the rectangle cross-section): a solid along the path |
| hemisphere | x, y, z (m, the centre of the flat face; z leave out for nought), radius (m): the dome points up |
| image_prop | texture (a texture in the drawing), height, width (m), x, y (m), crossed (true for two crossed planes), turn_to_view (false to stop it turning to the view; true if left out) |
| light | x, y, z (m; z leave out for 3), kind (directional, point or spot): a light for renders |
| line | x1, y1, x2, y2 (m) |
| locus | x, y (m): a 2D locus, a point marker |
| locus_3d | x, y, z (m): a 3D locus, a point marker in space |
| loft_surface | sections [[[x, y, z], ...], ...] (m, two or more, each its points in order), smooth (true: each section is a smooth curve through its points; false, the default: straight lines), ruled (true: straight between sections), solid (true: closed into a solid) |
| nurbs_curve | points [[x, y, z], ...] (m), at least two; through_points (true: the curve passes through each point; false, the default: the points pull it), degree (1 straight lines, 2 or 3 smooth, the default) |
| oval | x, y (centre, m), width, height (m) |
| points_3d | points [[x, y, z], ...] (m), up to 150 in one call, more in parts: 3D points for survey levels or a site model, left selected |
| polygon | points [[x, y], ...] (m), at least three |
| polygon_3d | points [[x, y, z], ...] (m), at least two: a 3D polygon through them |
| polyline | points [[x, y], ...] (m), closed (true or false) |
| radius_dimension | x, y (m, the circle's centre), radius (m) |
| rectangle | x, y (centre, m), width, height (m) |
| regular_polygon | x, y (centre, m), radius (m, centre to a corner), sides (3 to 100) |
| roof | points [[x, y], ...] (m, the outline, usually the outside of the walls), pitch (degrees, 30 if left out), pitches (one per edge, edge 1 from point 1 to 2), gables (edge numbers), overhang (m, 0.5), eave_height (m, 2.7), thickness (m, 0.2): a roof, hipped unless an edge is a gable |
| roof_face | points [[x, y], ...] (m, the outline with its overhang), low_edge [[x, y], [x, y]] (m, on its low side), pitch (degrees), height (m, of the low edge), thickness (m): one sloping roof plane, such as a skillion |
| rounded_rectangle | x, y (centre, m), width, height (m), corner (m, the radius of each corner) |
| site_model | points [[x, y, z], ...] (m), three or more, about 150 at a time, or points_class (a class: every 3D point on it, sent by points_3d in parts) or selected true: a Vectorworks site model built from them with no box; layer and class as on any shape |
| slab | points [[x, y], ...] (m, the outline, three or more), style (a slab style in the drawing) or thickness (m) for a slab with no style: a Vectorworks slab |
| sphere | x, y, z (m, the centre; z leave out for nought), radius (m) |
| square | x, y (centre, m), size (m) |
| text | x, y (m), text, size_pt (points, default 12) |
| wall | points [[x, y], [x, y]] (m, start and end), height (m; with peaks it is set to the lowest peak), style (a wall style in the drawing), or thickness (m) for a wall with no style, peaks [[along, height], ...] (m) for a top that follows a roof: a Vectorworks wall |

## Edit shapes (`edit_shapes`)

| Action | What it takes and does |
|---|---|
| add_solids | names (two or more extrudes or solids): one solid; they go inside it |
| add_surface | names (two or more overlapping closed flat shapes): one shape; the shapes are joined into it |
| align | names, edge (left, right, top, bottom, centre or middle) |
| clip | names (two closed flat shapes: the one to clip, then the one to clip it with): the overlap is cut out of the first; the second stays |
| contours | names (solids or NURBS surfaces), step (m, the height between contours; nought for one cut), height (m, of the first cut; leave out for nought): level contour curves through each |
| convert_to_3d_polygons | names: each becomes a group of 3D polygons |
| convert_to_nurbs | names, keep (true leaves the original): a group of NURBS from each |
| cut_hole | names [the shape to cut first, then each shape to cut out of it]: the cutting shapes are used up |
| delete | names |
| door_window | names (doors or windows, as Place named them), width and size_height (m, the size the palette's Size Reference measures), style (a door or window style in the drawing), configuration (a door: Sliding, Pocket for a cavity slider, Swing, Folding, Barn and the rest), sidelights (a plain door: false, one width in m for both sides, or [left, right]): each read back |
| duplicate | names, dx, dy, dz (m, how far the copy sits from the original; dz up) |
| duplicate_array | names, count, dx, dy, dz (m, the step between copies; dz up): up to 50,000 copies in one call and one Undo, each named up to 200 |
| extrude | names (closed flat shapes), height (m), bottom (m, leave out for nought): each shape becomes an extrude |
| grid | names (one object), across, down (how many each way, the original counted), gap (m, the clear space between them, rows going down the page) or dx, dy (m, the step east and north): up to 50,000 in one call and one Undo; use it for any regular rows of the same object |
| group | names (two or more) |
| interpolated_surface | names (single NURBS surfaces), u_points, v_points (more than the degree), degree (1 to 5, default 3): a rebuilt surface through that grid; the surface stays |
| intersect_solids | names (two or more extrudes or solids): the solid where they all overlap |
| intersect_surface | names (two closed flat shapes): a new shape where they overlap; both stay |
| join_walls | names [two walls], kind (l, t, x or auto): joins them at their nearest ends |
| mirror | names, axis (vertical flips left to right, horizontal flips top to bottom) |
| move | names [the objects], dx, dy (m, east and north, whatever the view) |
| move_3d | names, dx, dy, dz (m): moves in height too |
| move_to | names, class (a class in the drawing), layer (a design or sheet layer; a worksheet on a sheet moves to another sheet), either or both: puts them there, read back |
| offset | names, distance (m, more than nought grows, less shrinks), round_corners (true or false): a copy of each rectangle, circle, polygon or closed polyline, offset; the shape itself stays |
| palette | name (or selected, for the one object just drawn that has no name), or names [several on one layer, set together as a drafter selects them], fields ({label: value} in order, a button {label: "press"}, as the Object Info palette shows them, such as {"Manufacturer": "Generic", "Type": "Skid"}; leave out to read the palette and its choices), pane (shape, data or render; shape if left out), box_ok (true when a pressed button opens a box), box_fill, box_pick, box_press (as for menu_command): sets fields through the Object Info palette exactly as a drafter does, so the object's own palette rules run, and reads each back |
| phase | names, added (a phase name), removed (a phase name, or none): the phases the objects show in |
| pin_picture | names [one picture or object, or selected for what is selected, such as a picture just imported], pairs [[[from_x, from_y], [to_x, to_y]], ...] two or more (m): scales, turns and moves it so each point on it lands on the matching point on the aerial, best fit, one Undo |
| plugin_tab | name (a Stage, a Building or a Tent, as Place named it). reading: true gives the whole Control Panel tab as it stands, with actions: every change the tab takes and what each needs (keys [...] narrows it). tab {"action": one of those, ...} sends that change exactly as the tab does, lengths in mm: a Tent's deck, ballast, linings, rooms, walls, bays and its stairs and ramps; a Stage's rows and its whole stairs, ramps, docks, lifts and towers layout; a Building's doors, windows, aircon and internal walls. The shorthand still works: a Stage or Building, fields {row name or palette words: value} (leave out to read every row), Reset Layout: press; a Tent, side (Left Eave, Right Eave, Left Gable, Right Gable), bays [as listed; leave out for the whole side], field (wall, colour, fit, door, leaves, opens, place, from, exit, sign, light) and value, or field doors drawn, bay size, add bay or remove bay |
| record | names, record (a record format in the drawing), fields {field: value} (leave out to read): reads or sets the record's fields on the objects, attaching the record first. A TIC object's own settings go through its own fields |
| remove_wall_breaks | names (walls): takes out each wall's breaks and end caps, as the Remove Wall Breaks tool does; doors, windows and symbols stay; Control Panel 0.1.260 |
| rename | names (one object, a viewport too), to (its new name) |
| number | kind (a TIC kind), symbol, or names; where {field: value} to narrow, such as {"Type": "VMS"}; field (the field to write as the palette names it, or object name); pattern (words with {n} for the number and {any field} for that object's own value, such as {Parent Fence Name} G{n} or {Location} {Type}); order (west to east, east to west, north to south, south to north), start, step, digits (2 gives 01), restart_by (a field: numbering starts again for each value): names and numbers them all in one step, as Spotlight Numbering does. A way in keeps the name the Site Entry Points sheet gives it |
| take_settings | from (the object to take from), names (the objects to put it on), take [any of settings, records, class, fill, pen; settings and records if left out], except [fields to leave], only [the only fields to take]: as the Eyedropper picks up and applies. Each keeps its own name, number, ID and place, and works out its own length and counts |
| replace_symbol | names (placed symbols) or from (a symbol: every one of it in the drawing), symbol (the symbol to swap in; jobs bring_in fetches a library one), replace_class (true takes the new symbol's class; left out each keeps its own): each swapped where it stands, keeping its place, turn and records, as Replace on the Object Info palette does |
| revolve_with_rail | names [the profile, the rail it follows, a straight axis], three NURBS curves from Draw nurbs_curve: a surface turned about the axis along the rail; the curves stay |
| rotate | names, angle (degrees anticlockwise), x, y (m, the point to turn about; leave out for their middle); a Stage at 0 faces its audience up the plan |
| rotate_3d | names (3D objects, groups, symbols, plug-in objects), x_angle, y_angle, z_angle (degrees): each turned about its own 3D middle |
| select | names: selects those objects and nothing else, for hide_selected and show_only_selected; no names selects nothing |
| settings | names (Vectorworks objects, such as Door 1, or walls), fields {field: value} (leave out to read, with search to narrow): the object's own fields, as its plug-in names them, and for a site model its contour interval, major contours (every how many), plan style (Contours, Triangles and the rest), 3D style, labels and components below the surface (yes or no); a wall reads its ends, length, thickness, height and peaks and takes height, thickness, and peaks [[along, height above its layer], ...], which replace any it has; set and read back |
| shell | names (single NURBS surfaces, such as a Loft Surface), thickness (m): a shelled solid from each; the surface becomes part of it |
| stack | names, to (front, back, forward or backward): where they sit in their layer's stack |
| subtract_solids | names (the solid to cut first, then each to cut from it): one solid |
| tapered_extrude | names (closed flat shapes), height (m), angle (degrees the sides lean in, more than nought), bottom (m) |
| text_format | names (text objects), then any of: font (as the Text menu names it), size_pt, style (the whole style: plain, or every one wanted of bold, italic, underline and outline), align (left, centre, right or justify), vertical (top, top baseline, centre, bottom baseline or bottom) |
| texture | names, texture (a texture in the drawing; library_search kind texture and bring_in fetch one), part (all, the default, or top, sides, wall left, wall right, slab top or slab sides): each read back |
| ungroup | names (groups) |

## Place (`place`)

| Action | What it takes and does |
|---|---|
| batch | items [{action, inputs}, ...] (any number, each a Place action with its own inputs, such as bollards each at its own x, y): one call, each read back; a long list goes in parts of up to 300, one Undo a part. The same object in regular rows is Edit shapes grid |
| in_wall | object (door, window, or a symbol in this drawing), wall (its name, such as Wall 1), along (m from the wall's start), height (m above the wall's base; a window 0.9 if left out), flip (true to face the other side), swing (left or right), width and size_height (m, a door or window only), style (a door or window style in the drawing), configuration (a door: Sliding, Pocket for a cavity slider, Swing, Folding, Barn and the rest), sidelights (a plain door: false, the default, one width in m for both sides, or [left, right]): sets it into the wall, cutting its opening |
| object | kind; then by how the kind is placed: x, y (m) for a point object; x, y, length (m) from the start for a linear one (Fence Gate, Marker Point: the length and rotation carry its callout, so send a gate's callout 12 m or more out from the fence, clear of every gate; a gate turns to its fence and takes its size from Gate Width); x, y (centre, m), width, depth (m) for a Tent; points [[x, y], ...] (m), closed (true for an area) for one drawn along a path (Fence Run, Marker Area, Crowd Queue, Cable Ramp; the kinds installed are listed below); rotation (degrees); fields {"Palette words": value}; style (Title Block and Key, on a sheet layer, where their Position row puts them; they take no x and y) |
| symbol | symbol (a symbol in this drawing, by name), x, y (m), rotation (degrees). A stair: jobs library_search stair finds Vectorworks' own ready-made stairs in Defaults / Stairs / Stair Types; bring_in one, place it here, and it lands as a real Stair; then Edit shapes settings changes it, such as TotalRise, which sets the risers and the run |
| vectorworks_object | object (a Vectorworks object by name, such as Door or Revision Cloud; vectorworks_objects lists them); x, y (m) and z (m above its layer, below nought to go down) for a point object, or points [[x, y], ...] (m) and closed for one drawn along a path; length (m) for a linear one; width, depth (m) for a rectangle one; rotation (degrees); fields {"Palette words": value}; object_style (a Fence style the drawing holds; a Fence takes up to 16 points, the first again at the end to close it) |
| vectorworks_objects | search (part of a name; leave out for all), page (2 on for the rest of a long list): the Vectorworks objects Claude can place, with how each is placed |

## Drawing settings (`drawing_settings`)

| Action | What it takes and does |
|---|---|
| geoimage | map (satellite, the default, is Google Maps satellite; street is OpenStreetMap), x, y (centre, m, leave out for 0, 0), width, depth (m, leave out for 600 by 400): an aerial or street map under the site; the drawing must be georeferenced first |
| georeference | address (the site's street address or place name, with its town and country; found through OpenStreetMap) or latitude, longitude (GPS, WGS84); epsg (the coordinate system the customer chose; ask, never pick). Read the place found back to the customer |
| georeference_off | nothing: says how to take the georeference off; a script cannot |
| in_group | work_inside (yes or no, the customer's answer; leave out to read): whether Vectorworks is inside a group, symbol or other editing mode now, where anything drawn, placed or moved lands. Read it before any change; inside one, Draw, Place, Edit shapes and the change tools refuse until the customer presses Exit or says to work inside it |
| job_start | downloads (yes or no, the customer's answer; leave out to read): the start-of-job questions and what is answered. Draw and Place refuse until the downloads question is answered for the drawing, or Suite Preferences always allows |
| origin | x, y (m, the point that becomes 0, 0), or reset true for the internal origin; not on a georeferenced drawing |
| preference | name (as preferences lists it), value (on or off, or a whole number); reaches every drawing, no Undo: say so and give the old value |
| preferences | nothing: lists the Vectorworks preferences Claude can set, with their values now |
| scale | scale (the number after 1:, such as 350), layer (leave out for every design layer) |
| suite_preference | name (as suite_preferences lists it; a style as Tent style), value (on or off, a listed choice, a figure, or default), tool (for a tool's own row): reaches every new object on this computer, no Undo: ask first, say the old value |
| suite_preferences | tool (leave out for the switches, suite-wide rows and styles; a tool such as Tent for its own rows): the Control Panel's Suite Preferences on this computer, the values a new object starts with |
| units | units: m, mm, cm, ft-in (feet and inches), ft or in |
| working_plane | do (list, the default; save, with name, origin [x, y, z] m, normal [x, y, z] and x_axis [x, y, z]; delete, with name): saved working planes, read back; menu_command Next Working Plane makes one active |

## Organise (`organise`)

| Action | What it takes and does |
|---|---|
| active_class | name: the class new objects go on |
| active_layer | name: the layer the drafter works on |
| active_phase | phase (a phase name, next or previous): sets the active phase |
| arrange_sheet | sheet (a sheet layer), fit (true puts a viewport too big for the page on the usual scale that fits; then run it again): lays every viewport on it inside the page, biggest first, or says which does not fit and the scale that does |
| check | checks [{name, measure (x, y, width, depth for any object; distance (middle to middle) or plan_gap (clear gap) on plan to the object named in to; z, top, bottom, height, or gap to the object named in to, for 3D objects and walls), want (m, the plan figure), to, tolerance (m)}], tolerance (m, 0.01 if left out): each measured against the plan, PASS or FAIL; changes nothing |
| class | name: a new class; the active class stays as it was |
| class_attributes | name, then any of: line (#RRGGBB), fill (#RRGGBB or none), line_weight_mm, use_at_creation (yes or no): how objects on the class are drawn |
| class_colours | nothing: the suite's classes in this drawing with their line and fill colours, as the Colours tab lists them; class_attributes sets one |
| class_group | group (as class_groups lists it), prefix (blank puts the standard names back): renames every class in the group prefix-part, as the Control Panel's Classes tab does |
| class_groups | nothing: the suite's class groups in this drawing and what their classes are called now |
| class_options | option (as layer_options): how the classes other than the active one show |
| class_visibility | name, visibility (show, grey or hide) |
| clip_cube | on (true or false): the Clip Cube in a 3D view |
| data_visualisation | name (as data_visualisations lists it), target (a design layer or viewport; leave out for the active layer), on (true or false) |
| data_visualisations | nothing: lists the drawing's data visualisations |
| delete_layer | name (an empty layer, or a sheet layer with what is on it; not the active one), go (leave out first for a sheet that holds objects: it gives the line to ask the customer; true once they say yes): takes it out of the drawing |
| delete_worksheet | name (a worksheet): takes it out of the drawing |
| geometry | name (a drawn shape), question (contains, distance or closest with x, y; crossing with other, a second shape's name, or a line x, y to x2, y2): answered by Vectorworks itself, nothing changed |
| hide_selected | nothing: hides the selected objects from view; they stay in the drawing |
| layer | name, kind (design or sheet), scale (the number after 1:, design only; leave out for the active layer's), elevation (m, design only: the layer's height, such as a floor level), title (sheet only) |
| layer_options | option (Active Only, Gray Others, Gray/Snap Others, Show Others, Show/Snap Others or Show/Snap/Modify Others): how the layers other than the active one show |
| layer_order | name (a design layer), to (top or bottom): where it sits in the stack |
| layer_visibility | name (a design layer), visibility (show, grey or hide; the active layer always shows) |
| openings | nothing: every Vectorworks door and window, the wall it sits in, its size and style |
| overlay_layers | scale (the number after 1:; leave out for the active layer's): makes the layers an event drawing starts with, those missing only: Venue-Hardscape, Venue-Landscape, Venue-Buildings, Venue-Furniture, Event-Overlay, Event-Vendors and Event-Fencing. Use it for every event layout unless the customer names their own layers |
| page_size | sheet (a sheet layer), paper (A0 to A4, or ARCH A to E) and orientation (landscape or portrait), or width and height (mm): the page that sheet prints on, read back; arrange_sheet after |
| perspective | nothing: reads which perspective the view is in, standard or two-point, and its viewing distance |
| phase_edit | do (add, with name, date yyyy-mm-dd and description if wanted; rename, with phase and name; describe, with phase and description): Manage Phases' jobs with no box, read back |
| phases | nothing: the drawing's phases in order, the active one marked |
| picture | name (an imported picture, named by its file as it came in), width (m; keeps its shape), opacity (0 to 100, 100 solid), rename: sets each given and reads them back |
| project_sharing | leave do out to read whether the drawing is a Project Sharing working file; do (check_out or release) with layer (every object on it) or names, and box true once the customer is at Vectorworks (a check out also box_ok true, which answers its comment box OK), checks objects out or releases them |
| projection | projection (2D Plan, Orthogonal, Perspective for Normal Perspective, Narrow Perspective, Wide Perspective, Two-Point Perspective, Oblique Cavalier 45 or 30, Oblique Cabinet 45 or 30) |
| read_worksheet | name (a worksheet; leave out for the list, several joined by ;): reads it row by row as it shows |
| record_format | name (a new record), fields [field names]: a record of text fields to attach to objects |
| rename_class | name, to |
| rename_layer | name, to |
| render | mode (Wireframe, Hidden Line, Dashed Hidden Line, Shaded, Fast Renderworks, Fast Renderworks With Shadows, Final Quality Renderworks or Custom Renderworks), layer (a design layer; leave out for the active one) |
| saved_view | name: saves the layer, zoom and page as they are now |
| section_viewport | sheet (a sheet layer, or a design layer), start, end [x, y] (m, the section line), look (left or right of the line, walking start to end), depth, bottom, top (m; leave out for 100 m behind the line, from 1 m under the lowest floor to 200 m above), scale (the number after 1:), render (Hidden Line, the default, Dashed Hidden Line, Wireframe or Shaded), name (needed, such as Section A): a vertical section viewport, no box, with the drawing's layers and classes |
| sheet | number (the sheet layer's name, such as SK-02), title |
| sheet_views | sheet (leave out for every grid sheet): where each grid sheet's view sits on the ground; changes nothing, so Redo still works after it |
| sheet_view | do (move, with sheet, direction north, south, east or west, metres or leave out for one grid square; line_up, with sheet and to, another sheet): the Control Panel's own moves of a grid sheet's view; sheet_views reads where it sits |
| references | do (list, the default: every design layer that brings in another file, by layer import or by a design layer viewport, and the file; show_in_viewports, with layers [names, or leave out for all of them] and sheets [sheet layers; leave out for all]): shows those layers in every sheet viewport at once |
| copy_sheets | sheets [{sheet (a sheet to copy), number (the new sheet's number), title (its title; leave out for the old one)}, ...] up to 100, move [east, north] (m, how far the new site sits from the old; leave out to keep each view where it is): a new site's sheets from another site's, each with the same page, title block and viewports, each view moved by move. Then Update Sheets |
| title_block_styles | style (leave out for the list), settings (true adds what the style holds): Vectorworks' title block styles, how many title blocks wear each, and one style's layout parts, numbered. Changes nothing |
| title_block_style | style (one, a list, or all), then any of: settings {name: value}, remove [part numbers, a text's words, or {kind, width_mm, height_mm}], add_picture {name (a picture already in the drawing, brought in on a design layer), x_mm, y_mm, width_mm}, copy_part {part (number or a text's words), x_mm, y_mm, text}: changes the style and every title block wearing it, as editing the style's layout does. Use it for a logo or a field on every title block, or a part taken out of all of them |
| sheets | sheets [{sheet (its number now), number (the new number), title (the new title)}, ...] up to 300: renumbers and retitles them in one step, swapping numbers safely |
| show_only_selected | nothing: shows only the selected objects |
| standard_view | view (Top/Plan, Top, Front, Right, Bottom, Back, Left, or Right, Left, Right Rear, Left Rear, Lower Right, Lower Left, Lower Right Rear or Lower Left Rear Isometric) |
| story | name, elevation (m, the floor level), layers [design layers to put on it], level (the layer level type, Finish Floor if left out): a Vectorworks story, read back |
| unhide_all | nothing: shows every object hidden by hide_selected or show_only_selected |
| viewport | sheet, scale (the number after 1:), layers [design layers to show; leave out for all], hide_classes [classes], crop [x1, y1, x2, y2] (m, the area a plan shows; leave out for all its layers hold), name, view (Top/Plan, the default, or Front, Back, Left, Right or an isometric for an elevation), render (Hidden Line, the default for an elevation, Wireframe, Dashed Hidden Line or Shaded) |
| viewport_scale | name (the viewport's name), scale (the number after 1:): sets that viewport's scale and reads it back |
| viewport_visibility | name (the viewport's name), layers {layer: show, grey or hide}, classes {class: show, grey or hide}: changes what one viewport shows and leaves the drawing and every other viewport as they are |
| worksheet | name (a new worksheet), rows [[cell, cell], ...]: the first row is the headings; a cell starting = is a worksheet formula; up to 200 rows of 12. Read the drawing first for the figures |
| worksheet_on_sheet | name (a worksheet), sheet (a sheet layer), x, y (m on the paper from the page's top left corner to the worksheet's; leave out for 10 mm in): puts the worksheet on the sheet |

## Suite jobs (`suite_jobs`)

| Action | What it takes and does |
|---|---|
| add_to_workspace | command (one menu_command said is not in this workspace) or tool (a universal name vw_tools all lists as not in this workspace), go (leave out first: it gives the line to ask the customer; true once they say yes): puts it in a menu called Claude, the workspace backed up first. It runs from the next step |
| audit | go (leave out first: it gives the line to say to the customer; true once they say Go), folder (downloads or last): audits the drawing in front and writes the workbook. Changes nothing in the drawing. Then audit_report, words (the report JSON the audit asks for): TIC's server builds the report page from it |
| bring_in | file, kind, name (as library_items lists them): brings that resource into the drawing's Resource Manager |
| close | nothing: Claude never closes a drawing, and says so |
| create_grid_sheet | first run drops a frame box on the grid: paper (A0 to A4), orientation (landscape or portrait), scale (the number after 1:), sheet_no, sheet_title, across, down (sheets in a block), overlap (per cent), start (centre or origin), index, title_block, key (true or false), title_block_style, key_style, viewport_style; leave any out for the drawing's own defaults. Move the box if the customer wants, then run it again with nothing to make the sheet from the box |
| empty_claude_menu | go (leave out first: it lists what the Claude menu and Claude tool set hold and gives the line to ask the customer; true once they say yes): takes every command back out of the Claude menu and every tool out of the Claude tool set, the workspace backed up first |
| event_brief | folder (downloads, last, or the path of a folder the customer names): saves a blank Event Brief for the organiser to fill in. Writes a file |
| export | command (a Vectorworks File > Export command by its words, such as Export STL, Export OBJ or Export MVR, or Save as Template), name (the file's name, with no folder), go (leave out first: it gives the line to ask the customer; true once they say yes), cloud (true only for Export VGX, once the customer says yes to uploading the model to their Vectorworks Cloud), box_fill, box_pick, box_press (as menu_command takes them, for its options box; left out it takes its defaults): writes the file into Downloads through Vectorworks' own export; Control Panel 0.1.257 |
| export_dwg | name (a file name), folder (downloads, last, or the path of a folder the customer names), go (leave out first; true once the customer says yes): a DWG of the drawing with no box, with the DWG settings last used |
| export_ifc | name (a file name), folder (downloads, last, or the path of a folder the customer names), go (leave out first: it gives the line to ask the customer; true once they say yes): an IFC of the drawing with no box, once its IFC settings are saved |
| export_image | nothing: says why there is no image export, and what to use |
| find_grid_location | start (a grid square, such as C4), end (leave out for one square): outlines it in red and zooms to it |
| geepers_preview | which (place, the default, for the selected places; all for every place): what Geepers would show for each, its rows and checks, as the Control Panel's Preview Place and Preview Geepers Listing. Sends nothing |
| grid_overlay | scale (only asked when the design layers disagree): places the grid over everything drawn, as TIC-ES Place Grid Overlay does; one grid a drawing |
| import | command (a Vectorworks File > Import command by its words, such as Import STL, Import STEP, Import MVR or Import PDF, or Create Gobo Texture with its picture, or Create Plant Styles from List with its list), file (its full path on this computer, or its name in Downloads), box_fill, box_pick, box_press (as menu_command takes them, for its options box; left out it takes its defaults): imports the file through Vectorworks' own import, for the kinds import_file does not do; Control Panel 0.1.257 |
| import_event_brief | file (its name in Downloads, or last for the newest filled Event Brief there), site (the Site Name; leave out when the file has one site), go (leave out first: it says what it will lay and replace; true once the customer says yes): imports the brief onto the event, site, Way Ins, contractor and equipment sheets |
| import_file | file (its full path on this computer, or its name in Downloads): imports a DXF, DWG, IFC, OBJ, 3DS, IGES, SAT, Parasolid (x_t), SketchUp, PNG, JPG or TIF into the drawing in front with no box. A DXF or DWG on a georeferenced drawing lands on its real-world position, its numbers read in the drawing's coordinate system: say which system that is first. units (OBJ only: what one unit in the file is, mm, cm, m, in or ft; ask). x, y (an image only: its centre, m), name (an image only; its file name if left out). check (true reads a DXF's or OBJ's own size, or a SketchUp file's units, and imports nothing: do this first and put the size to the customer). go (true once the customer has said yes to a big file; leave out first) |
| install_library | search (words such as amenities coates; leave out for its sections), ticks [keys as it lists them in brackets, or a code/* for all a supplier offers], go (leave out first; true once the customer says yes): installs styles and units from the TIC library into the drawing, as TIC-ES Install Library does |
| library_download | file (as library_search lists it), go (leave out first: it gives the line to ask the customer; true once they say yes; not needed when Suite Preferences says download without asking): downloads that online library file |
| library_files | search (part of a file name, such as tree or toilet): files in Vectorworks' own libraries |
| library_items | file (as library_files lists it), kind (symbol, texture, hatch, line type, wall style, slab style, material, text style, record or render style; symbol if left out), search (part of a name; leave out for all): what that file holds |
| library_refresh | go (leave out first; true once the customer says yes): refreshes the Vectorworks library list |
| library_search | search (part of a name, such as oak or sofa), kind (symbol, texture, hatch, line type, wall style, slab style, material, text style, record, render style or data visualisation; symbol if left out): every Vectorworks library item that matches, its file, and whether it is on this computer or online |
| menu_command | command (as the menu shows it; menu_commands lists the ones in this workspace), box (true once the customer is at Vectorworks, for a command that opens a box), box_ok (true: the Control Panel answers the box OK with its defaults, after typing box_fill [figures] into its fields in order, choosing box_pick [the words of a choice for each list in the box, in order, '' to leave one] and pressing box_press [buttons such as Solve or Calculate, whose answer is read back; figures after a '>' in box_fill are typed once those presses are done, for a field a press wakes or changes (Control Panel 0.1.305); row 2 (or a row's words) ticks that row of a table, as in Split Record Format; click row 2 ticks it with the real mouse, for a table that takes nothing else, as Create Plant Style from Catalog (Control Panel 0.1.345); a tick box's words tick it; a press not on this box waits for the next]; Control Panel 0.1.236), points ([[x, y], ...] in m, clicked after the box, for a command that then asks for a click, such as Site Model from Boundary's grid origin; Create Sheet List takes its two corners this way, clicked for real by Control Panel 0.1.271). folder (downloads: a folder window the box opens, as Start Batch Render's Choose..., is answered with Downloads; Control Panel 0.1.305). One Undo step. Commands that open a file window, save, send, quit or change the workspace are refused |
| (last year's objects) | to put last year's objects where they stood in this year's drawing: open_drawing last year's, Edit shapes select the objects, menu_command Copy, open_drawing this year's, organise active_layer the layer they belong on, then menu_command Paste in Place. Vectorworks keeps every position; one Undo takes the paste back |
| menu_commands | search (part of a name; leave out for all): the Vectorworks menu commands in this workspace Claude can run. File menu commands are not among them: sheet_pdf, publish_set, export_dwg, export_ifc, import_file, save and save_as do those jobs |
| navigation | job (list, the default; on; link_to; route_through; publish; click_map), places (numbers or names, or all, the default), value (link_to: Drawing, Geepers, Google Maps or what3words; route_through: the way in's number, blank for none), mode (publish: changed, new or all), go (publish: leave out first, true once the customer says yes): the Control Panel's Navigation tab for every place in the drawing. on, link_to, route_through and publish change the drawing, one Undo step |
| open_drawing | name (a drawing's file name), folder (downloads, last, or the path of a folder the customer names): opens it with no file window; the drawing in front stays open |
| plan_pdf | file (a PDF's name in Downloads; leave out to read which is chosen): the plan PDF the Clickable Plan Set page is made from, as Choose plan PDF in Generate Reports |
| print | nothing: Claude does not print, and says what to use (sheet_pdf, publish_set) |
| publish | event (leave out first to list the events on the licence's portal; on the TIC client portal client/event), event_name (a new event on a customer's own portal only), go (leave out first: it gives the line to ask the customer; true once they say yes): publishes the report pages the last reports job wrote to that event's page |
| publish_set | set (a Publish saved set, exactly as the Publish box names it), folder (downloads, last, or the path of a folder the customer names), go (leave out first; true once the customer says yes): runs the set with no box, PDFs or images as the set says |
| refresh | scope (all, or selected for the selected TIC objects on the active layer), give_rows (true gives older styles the rows their plug-in gained; ask the customer) |
| reports | names [report titles as the list gives them, or all], html, data, excel, open, review (true or false: the report page, the data file, the Excel workbook, open the worksheets, a page the client can mark up), folder (downloads, last, or the path of a folder the customer names), layers [design layers; leave out for those showing]. Writes files: say so first |
| save | go (leave out first; true once the customer says yes); name and folder only for a drawing never saved: saves the drawing |
| save_all | go (leave out first: it gives the line to ask the customer; true once they say yes): saves every open drawing over its own file, as File > Save All does. A drawing never saved is left unsaved: save_as saves that one |
| revert | go and box_ok (leave both out first: it gives the line to ask the customer; both true once they say yes): takes the drawing back to its last saved version, as File > Revert to Last Saved Version does. Every change since that save is lost and Undo cannot bring it back |
| save_as | name (a file name), folder (downloads, last, or the path of a folder the customer names), go (leave out first; true once the customer says yes): saves the drawing as a new file, which becomes the drawing in front |
| sheet_pdf | sheets (sheet layer names as the Navigation palette shows them, or leave out for all), name (a file name), folder (downloads, last, or the path of a folder the customer names), dpi (leave out for 150; 300 for print), go (leave out first; true once the customer says yes): one PDF of those sheets with no box |
| switch_workspace | name (a workspace on this computer; leave out for the list and whether Vectorworks has been switched), go (leave out first: it gives the line to ask the customer; true once they say yes): puts another Vectorworks workspace in front, as Tools > Workspaces does |
| fill_event_brief | event (client/event; leave out first to list the events this licence can fill), event_values {question: answer} for the event page, site (a Site Name in the brief) with site_values {question: answer}; a table or list question takes rows [[cell, cell], ...] and replaces the whole table. go (leave out first: it reads old against new to say to the customer; true once they say yes): fills the event's brief on the portal from the customer's words, the questions as the Event Master and Site Master rows name them; sync_event_brief then brings it into the drawing |
| sync_event_brief | event (client/event; leave out first to list the events this licence can sync), site (the Site Name; leave out when the brief has one site), go (leave out first: it says what it will lay and replace; true once the customer says yes): brings the client's filled Event Brief straight off the TIC client portal and imports it onto the event, site, Way Ins, contractor and equipment sheets. Running it again picks up their changes |
| sync_event_vendors | event (leave out first to list the events this licence can sync vendors from; on the TIC client portal client/event), go (leave out first: it says what it will import; true once the customer says yes): brings the event's vendors straight off its portal onto the Site Vendors worksheets, the same as importing a Vendors form. Running it again picks up their changes |
| trace_site | x, y (the area's centre, m), width, depth (m, up to 3000 each; leave all four out for the Geoimage's area), only [roads, drives (driveways and car park aisles), paths (footpaths), lawns, hardstand, buildings, trees; leave out for all], trees [[x, y, canopy m], ...] (trees Claude finds on the aerial that the data lacks; with only [trees] it adds just those), roundabouts [[x, y, outer m, island m], ...] (each roundabout measured off the aerial, kerb to kerb and the island; it wins over the data's size), widths [[x, y, m], ...] or [[x, y, m, degrees], ...] (a street's width kerb to kerb measured off the aerial, at the point midway between its kerbs, and if given the direction its kerbs run; the street runs through that point and takes the width out to its junctions), kerbs [[[x, y], ...], ...] (points along a slip lane's outer kerb measured off the aerial, m, four or more; the slip lane's curve is fitted to them), dashed [[[x, y], [x, y]], ...] or [[x, y], [x, y], dash m, pitch m] (a dashed line measured off the aerial, end to end; 0.6 m dashes every 1.1 m if left out), islands [[[x, y], [x, y], [x, y]], ...] (each traffic island's corners measured off the aerial, m, a kerbed middle strip as its four corners; they win over the islands worked out from the kerbs), canopy (a canopy graphic from Vectorworks' Defaults/Existing Tree/2D Canopy/Canopy 2D.vwx, such as 1. ET-20; leave out for TIC's sketched pen line canopies), replace (true takes out what is on the layer first; ask the customer), layer (Base Map if left out): on a georeferenced drawing, draws road surface, paths, lawns, hardstand, buildings as Massing Models and trees as Existing Trees from OpenStreetMap and Microsoft footprints, fetched by TIC's server, one Undo step |
| update_sheets | nothing: brings every grid sheet up to date with the drawing |
| vendors_form | folder (downloads, last, or the path of a folder the customer names): saves this drawing's Vendors form, filled from its Event Brief, as TIC-ES Generate Vendors Form does. Writes a file; Pro |
| vw_help | search (a few words, such as roof face) lists Vectorworks' own help pages on this computer; page (as search lists it), part (0 first) reads one as text. Read how a thing is made before making it |
| vw_mcp | (no inputs): whether Vectorworks' own MCP server is running on this computer, and its tool groups. The next three actions need it |
| vw_mcp_start | (no inputs): starts Vectorworks' own MCP server with its scripting tools off; start it again when the server answers nothing |
| vw_mcp_stop | (no inputs): stops Vectorworks' own MCP server; the Control Panel's Claude link tab has the same switch |
| vw_tool | tool (its name as vw_tools lists it), modes ([{modeName or modeIndex, value}] as vw_tool_modes lists them, set as the tool is picked), points ([[x, y], ...] in m, or [x, y, z] for a face or edge in a 3D view, clicked in order as a drafter clicks), box ([figures] typed into the tool's settings box in order before OK, such as [50] for a Fillet Edge radius in mm), finish (true ends a path tool; true by default for 3 points or more), drag (true presses at the first point and lets go at the last, for a marquee, clip or a wall edit), press ([mode bar buttons by index or name, pressed after the clicks, such as [0] for Fillet Edge's check button]), snap (true clicks on screen with snapping, to catch an edge, face or corner), stay (true leaves the tool picked after the clicks), more (true goes on with the tool a stay call left picked, for a tool that opens a box between its clicks, such as Circuiting: one point a call), keys (Windows only, Control Panel 0.1.359: text typed on the keyboard after the clicks into the drawing's data bar, such as \t6\t2\r\r for a 6 by 2 rectangle; a box the tool or a press opens takes its figures through box; 	 is Tab and 
 is Return): draws with any Vectorworks tool, TIC's own included, and reads back what it made or changed; a tool that edits works on what is selected or clicked |
| vw_tool_modes | tool (its name as vw_tools lists it): the tool's mode bar, each mode with its choices, for vw_tool modes |
| vw_tools | search (part of a tool or tool set name, such as Spotlight; leave out for the first 100), all (true lists tools not in this workspace too, with the name add_to_workspace tool takes): Vectorworks' own tools in this workspace by the name vw_tool takes, TIC's among them, each with how it is drawn (point takes two clicks, where and which way; line, box or path) |

## Look (`look`)

| Action | What it takes and does |
|---|---|
| area | x, y (the middle, m), width (m across the picture), grid (true lays a measuring grid over it for the picture: yellow every 1 m, magenta every 5 m, labelled x, y in metres; up to 120 m across; read positions off the aerial with it, never guess): zooms to that area and gives its picture; the view stays there |
| sheet | sheet (the sheet layer's name, such as SK-01): shows that sheet for the picture, then goes back |
| view | nothing: a picture of the Vectorworks window as it is now |
