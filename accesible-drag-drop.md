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

Elk element dat sleepbaar is moet bereikbaar zijn door middel van het toetsenbord. Sommige elementen zijn al bereikbaar met alleen het toetsenbord. Voor de elementen die dat niet zijn, kan men de `tabindex` attribute gebruiken. \

Een tabindex attributev value van 0 zet de elementen in tab volgorde die gelijk is aan de volgorde dat de elementen in de bron staan. Een negatieve value zorgt ervoor dat het niet in de tab lijst staat. Een negatieve waarde kan men gebruiken om custom toetsen te gebruiken.

### Identify draggable objects

Elementen die sleepbaar zijn moeten een `aria-grabbed="false"` attribute hebben, om aan te geven dat de elementen sleepbaar zijn, maar momenteel niet geselecteerd zijn.

**Het is belangrijk dat men ook visuele feedback geeft aan gebruikers die alleen het toetsenbord gebruiken.** Dit kan men bereiken door CSS selector `:focus` te gebruiken.

### Ensure the user can initiate the drag operation with the keyboard

Het moet mogelijk zijn voor de gebruiker om één of meerdere elementen te selecteren om te verslepen. Voor elk item dat is geselecteerd moet `aria-grabbed` op `true` worden gezet. Voor het selecteren kan men een [keydown event](https://developer.mozilla.org/en-US/docs/Web/API/Document/keydown_event) gebruiken.

#

Notitie van Marten: Gebruik `li[aria-grabbed='true']` voor visuele feedback. Plus controleer of `aria-grabbed === true` om ervoor te zorgen dat het element ook gedeselecteerd kan worden.

#

### Identify the drop targets

Nadat de sleepbare elementen zijn geselecteerd, moeten toegestane targets geidentificiteerd worden. Hier kan men `aria-dropeffect` voor gebruiken. Ook hierbij voegt men een class toe voor visuele feedback.

### Ensure drop can be executed using the keyboard

Door een navigatie menu te laten verschijnen kan men het gewenste target kiezen.

### Cancelling the drag operation

### Cleaning up after drag and drop operations

## Current Support
