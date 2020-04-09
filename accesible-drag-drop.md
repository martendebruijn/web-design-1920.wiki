# Accesible Drag and Drop Elements

Source: [source](https://dev.opera.com/articles/accessible-drag-and-drop/)

## WAI-ARIA

WAI-ARIA biedt twee properties om drag and drop toegankelijker te maken voor gebruikers met assisterende technolgoieën:

- `aria-grabbed`
- `aria-dropeffect`

### aria-grabbed

Aria-grabbed geeft aan of een element is 'grabbed'.

- `true` Indicates the element has been selected for dragging.
- `false` Indicates that the element is not currently selected for dragging, but can be made available for dragging by setting the property to `true`.
- Als het element geen aria-grabbed property heeft, is het element niet sleepbaar.

### aria-dropeffect

Aria-dropeffect geeft aan wat voor een operatie gebeurt, als het element gedropt wordt. Meerdere waardes zijn mogelijk.

- `copy` The source is duplicated and dropped on the target.
- `move` The source is removed from its current location and dropped on the target.
- `reference` A reference or shortcut to the source object will be created in the target.
- `execute` A function supported by the target is executed using the drag source as the input.
- `popup` A popup menu or dialog is presented so the user can choose one of the supported operations (copy, move, reference and execute) or other drag functionality.
- `none` The target will not accept the source.

## The HTML 5 drag and drop event model

### The draggable Attribute

### The dropEffect Attribute

### Ensure objects can be reached using the keyboard

### Identify draggable objects

### Ensure the user can initiate the drag operation with the keyboard

### Identify the drop targets

### Ensure drop can be executed using the keyboard

### Cancelling the drag operation

### Cleaning up after drag and drop operations

## Current Support
