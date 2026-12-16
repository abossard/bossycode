# Visual design reference

## Diagram selection

- Use a module flowchart by default.
- Use a sequence diagram if the main risk is the order of calls or the lifecycle.
- Use a state diagram if the main risk is a change of state or a recovery path.

## Boundary map

- Save editable source with the visual.
- Choose from Mermaid, draw.io, or a diagram canvas. Use the format the user prefers if available. Report if it is not.
- Show the changed owners, the contracts between them, and the calls that cross boundaries. Link to source paths. Keep unchanged boundaries small and label them.
- For a recommendation, show new boundaries. Mark the links that you add, change, or remove. Keep the direction of dependencies separate from the flow of data.
- Check that labels read clearly in dark mode. Support the diagram with text and tables.
- Use `<br/>` for line breaks in Mermaid labels.

## Check the visual

Check that labels are clear, that each edge has a clear meaning, and that the map matches the source code.
Finish when the rendered map and the editable source show the same boundaries.
