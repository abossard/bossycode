# Visual design reference

Use this guide to draw a boundary map.

## Diagram selection

- Use a module flowchart by default.
- Use a sequence diagram when call order or lifecycle is the primary risk.
- Use a state diagram when state transitions or recovery paths are the primary risk.

## Boundary map

- Save editable source with the visual.
- Select from user preferences and available tools: Mermaid, draw.io, or a diagram canvas. Report any missing format.
- Draw the changed owners, cross-boundary contracts, and real calls, linked to source paths. Keep unchanged boundaries small and labeled.
- For a recommendation, draw new boundaries and mark added, changed, and removed links. Keep dependency direction separate from data flow.
- Keep labels readable in dark mode, and back the visual with text and tables.
- Use `<br/>` for line breaks in Mermaid labels.

## Check the visual

Check readable labels, edge meanings, and agreement with the source code.
Finish when the rendered map and the editable source show the same boundaries.
