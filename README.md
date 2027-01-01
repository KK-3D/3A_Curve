# 3A_Curve Modifier

3A_Curve is a mesh modifier for LightWave Layout. Draw a path in the viewport, then use its points to shape a tube, a square-section sweep, or a wall. One modifier can hold several paths. Each has its own curve ID, so you can return to a particular wall or tube and edit its points. You can also animate how much of a path is occupied by geometry and where that geometry sits along it.

## Getting started

1. Extract the plugin archive to a permanent folder. In Layout, use **Add Plugins** and select `3A_Curve.p`.
2. Select the object that will own the modifier. A null is a convenient starting point for a new shape. Open **Object Properties**, choose **Add Modifier → 3A_Curve**, and select the modifier to edit it.
3. In **Curve**, choose **Type → Tube** and **Mode → Line**. Left-click in the viewport to place the first point. Click again to create a second point and define the first span. Keep the button down after placing a point to adjust it immediately.
4. Add a third point, then drag it to reshape the tube. Hold **Ctrl** during the drag to align it with a neighbouring point. Release **Ctrl** while still dragging to resume free movement.
5. Enable **Handle** in **Display** for axis-constrained editing. To inspect just the generated shape, turn off **Show Curves** in **Render**. Save the Layout scene to keep the modifier and its settings.

## Viewport controls

A *span* is the part of a path between two consecutive control points. The *active curve* is the path selected by **Curve ID**. Select its owner and the modifier before editing. Selecting another scene item prevents viewport clicks from changing the modifier's points.

<img width="1433" height="1262" alt="Captura de ecrã 2026-11-18 223002" src="https://github.com/user-attachments/assets/b6837b1a-8ac5-46ff-8f09-d85650ca30db" />

| Input | Action |
| --- | --- |
| Left-click empty space | Append a point to the active curve. Keep holding the button to drag the new point before committing its position. |
| Left-click a point | Select the point and update **Point Number**, its coordinates, and its point-specific controls. Drag to reposition it. |
| Middle-click a span | Insert a point between the two existing points. Use this to refine the middle of a path without extending either end. |
| Right-click a point | Remove the point under the pointer. To remove the final point regardless of pointer position, use **Delete Last Point**. |
| Shift + left-click a point | Add a point from the active curve to the selection. |
| Shift + left-drag | Draw a selection box around points on the active curve. The translation handle moves to the centre of the selection. |
| Shift + left-click empty space, or Esc | Clear the point selection. |
| Hold Ctrl while dragging | Align the moving point to adjacent points. This also works during initial placement and handle drags. Release Ctrl to move freely again. |
| Right-click a Bézier handle tip | Switch between linked and independent tangent editing. Click the tip again to restore straight-line alignment between the handles. |
| Ctrl + Z / Z | Undo / redo a modifier edit. The **Undo** and **Redo** buttons provide the same actions. |

In perspective view, place the pointer over the scene surface where the point should land. In open space, use the ground plane as the placement reference. New points respect the ground limit at Y = 0. For an exact elevation or a position that is difficult to judge in perspective, select the point and enter its coordinates. **Snap to Grid** applies in both perspective and orthographic views.

## Curve

The **Curve** tab contains the main editing controls and the **Tiper**, **Bazier**, **Wall**, **Layer**, and **Display** subtabs. Some controls stay visible but inactive until their geometry type or parent option is enabled.

| Control | How to use it |
| --- | --- |
| **Undo / Redo** | Step backwards through edits made in the modifier or reapply an undone edit. Use these controls at the top of the panel when working with the mouse. |
| **Type** | Choose **Tube** for a round cross-section, **Cube** for a square cross-section swept along the path, or **Wall** for a wall with independent height, thickness, and alignment. |
| **Mode** | **Line** joins consecutive points with straight spans. **Curve** and **Spline** provide curved interpolation. Switch between them while looking at the same control points to choose the bend you want. |
| **Tube Radius** | Set the cross-sectional size of the sweep. For a round tube, a 50 mm radius gives a 100 mm diameter before tapering. |
| **Tube Sides** | Set the number of sides around a tube. Increase it for a rounder silhouette, or reduce it for a faceted profile. A cube sweep has a square profile. |
| **Steps per Span** | Set subdivisions along each span. Increase this to smooth curved paths. Wall starts at 1 to keep straight runs simple. Returning to a sweep restores its previous subdivision setting. |
| **Close Curve** | Connect the last point to the first to form a continuous loop. Use it after placing the final distinct corner of a perimeter. |
| **Draw Points** | Show the control-point markers for viewport editing. Hovering over a point highlights it and slightly enlarges the marker. |
| **Point Number** | Choose the active point by its number. Selecting a point in the viewport updates this field automatically. |
| **Point Position X / Y / Z** | Read or enter the selected point's coordinates. Edit one field to move the point along a single axis while preserving the other coordinates. |
| **Delete Last Point** | Remove the most recently appended end point from the active path. Use a right-click directly on a point to remove a specific interior point. |

### Tiper — shape the ends of a sweep

The start is the first point in drawing order. The end is the last. Enable either end independently for Tube or Cube. The initial settings are **10%** thickness and **400 mm** length at each end.

| Control | Effect |
| --- | --- |
| **Taper Start** | Switch tapering on or off at the start. |
| **Start Thickness (%)** | Set the remaining thickness at the start as a percentage of the full profile. Lower values produce a finer tip. |
| **Start Length** | Set the distance over which the start grows to full thickness. A longer distance gives a more gradual transition. |
| **Taper End** | Switch tapering on or off at the end. |
| **End Thickness (%)** | Set the remaining thickness at the last end. Use 100% to retain the full profile there. |
| **End Length** | Set the distance over which the profile narrows towards the end. |

For a cable with one narrow tip, enable **Taper End**, set **End Thickness** to 10%, and adjust **End Length** until the transition occupies the desired length of cable. When travel animation is active, the tapers follow the ends of the visible segment.

### Bazier — edit point tangents

Select a point on a Tube or Cube path and enable **Bezier**. It is off by default. The incoming handle controls how the preceding span approaches the point. The outgoing handle controls how the following span leaves it.

The two tips start on a straight line through the point. Drag a linked tip to change the tangent direction on both sides. Right-click a tip to edit it independently, for example to create a sharp change of direction on one side. Right-click it again to realign the pair. **Incoming Handle X / Y / Z** and **Outgoing Handle X / Y / Z** let you enter the corresponding handle offsets numerically.

### Wall — build and round wall corners

| Control | Effect |
| --- | --- |
| **Wall Alignment** | **Center** places half the thickness on either side of the path. **Left** and **Right** place the wall on the chosen side, measured in the direction from the first point towards the last. Use one-sided alignment when the drawn path represents a wall face. |
| **Wall Height** | Set the vertical extent of the wall. The initial height is 3 m. |
| **Wall Thickness** | Set the distance between the wall faces. The initial thickness is 200 mm. |
| **Round Corner** | Enable rounding at the selected corner. Select each corner individually to choose which turns should remain sharp. |
| **Corner Radius** | Set how far the rounded bend extends into the adjoining straight runs. |
| **Corner Segments** | Set how many sections describe the rounded bend. Increase this value to smooth the bend while retaining its radius. |

To draw an L-shaped wall, place the first two points along one axis. Append a third point and hold **Ctrl** as you drag it into perpendicular alignment with the second. Select the middle point to round just that corner. Use **Corner Radius** for the size of the turn and **Corner Segments** for its smoothness.

### Layer — manage independent paths

**Add Curve** starts another path in the same modifier and assigns it a new **Curve ID**. Switch the ID to resume editing a previous path. **Curve Color** sets its guide colour for identification in the viewport. The active guide is heavier. Secondary guides are thinner, closely dashed, and shown at approximately half opacity, with point markers half the active size.

You can snap a point to a line belonging to another ID while keeping the paths independently editable. This is useful for placing a branch against a main run. **Union**, off by default, combines generated geometry across curve IDs. Switch it off to keep the generated meshes separate. Selecting the ID still determines which path receives point edits.

### Display — handles, snapping, and measurements

| Control | Effect |
| --- | --- |
| **Handle** | Show the translation handle at the selected point or at the centre of a multi-point selection. Drag an axis for one-axis movement or a coloured plane control for movement along two axes. Geometry follows the selection during the drag. |
| **Selection Box Color** | Set the colour of the rectangle used for box selection. |
| **Handle Scale** | Adjust the displayed size of the handle. The default is 1 m. Its viewport presentation adjusts as you zoom. |
| **Add Dimension** | Display the distance between consecutive points in the viewport. Use it to check the spacing of a wall layout or the displacement between tube control points. |
| **Add Angle** | Display the angle in degrees between adjoining spans. A corner needs a preceding and a following point for an angle to be defined. |
| **Snap to Grid** | Constrain placement to the viewport grid. It starts disabled. Enable it for regular spacing, and use Ctrl during a drag when alignment to a neighbouring point is also required. |

The handle uses magenta for X, lime green for Y, and blue for Z. The XY plane control is magenta, YZ is green, and XZ is blue. For example, drag the blue XZ plane control to move a selection across the floor while preserving its height.

## Motion

Enable **Animate Along Curve** to generate geometry along a moving portion of the path. **Travel Position** sets where that portion begins along the curve, expressed as a percentage. **Travel Length** sets how much of the path it occupies. Adjust position to move a segment, length to grow or retract it, or both to control its leading and trailing ends.

Use the envelope button beside an animatable numeric field to edit its LightWave animation channel. Motion also exposes the taper parameters and **Tube Radius**, **Tube Sides**, and **Steps per Span**. These are the same geometry settings available in Curve. The four numeric taper fields can each have an envelope. **Taper Start** and **Taper End** are on/off switches. Radius changes profile size, while animated sides and steps change subdivision counts in whole numbers.

**Example — move a tapered tube along a path**

1. Draw an open tube and enable **Taper Start** and **Taper End**. Set the thickness and length of each tip.
2. In **Motion**, enable **Animate Along Curve** and set **Travel Length** to 20%.
3. Open the envelope for **Travel Position**. At the first frame, set a key at 0%. At a later frame, set a key at 80%.
4. Scrub the timeline. The visible section travels along the path, carrying its tapered ends. To make it grow during the move, add keys to **Travel Length** as well.

## Render and visibility

| Control | What it affects |
| --- | --- |
| **Show in Viewport** | Displays the generated geometry in Layout while you work. Turn it off to inspect the guide on its own. |
| **Show in Render** | Includes the generated geometry in the rendered image. Turn it off when the path is only a layout aid. |
| **Show Curves** | Displays the viewport curve guides. It starts enabled. Turn it off to inspect the tube, cube, or wall without the guide overlay. |

The modifier's **On** switch in the modifier list controls the whole modifier, including its geometry and guides. For a path built on a null, the modifier supplies the generated geometry and its dedicated surface. Use the geometry visibility controls to decide where that output appears.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| A point is visible but cannot be selected. | Select the owning scene item, select **3A_Curve** in its modifier list, then check **Layer → Curve ID**. Secondary curves remain visible as references. |
| Clicking extends the path when you wanted to split a span. | Middle-click directly on the span. A left-click in empty space appends a point. |
| The wall sits on the opposite side of the guide. | Check the drawing direction and switch **Wall Alignment** between **Left** and **Right**. |
| A curved tube looks faceted. | If the outline is angular around the tube, increase **Tube Sides**. If the bend is angular along its length, increase **Steps per Span**. For a rounded wall corner, adjust **Corner Segments**. |
| The guide is visible but the mesh is missing. | Check **Show in Viewport**, confirm that the path has at least two distinct points, and check **Travel Length** if animation is enabled. For a missing mesh in the final image, check **Show in Render**. |
| Layout asks for the modifier when reopening a scene. | Register the installed plugin through **Add Plugins**, then reopen the original scene so Layout can resolve its saved modifier. Keep the plugin in a permanent location. |
