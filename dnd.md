# How to make a drag and drop component

Source: [HTML - Living standard](https://html.spec.whatwg.org/#dnd)

1. Maak elementen 'draggable' door `draggable="true"` toe te voegen.
2. Maak een event listener voor `dragstart`, die de gesleepte data opslaat. De event handler controleert of het niet slepende element geen tekst selectie is, slaat de data op in het DataTransfer object en zet de toegestane doel-effecten.
3. Voeg aan het target element een `dragenter`, `dragover` en `drop` event handler.
4. Voeg, indien nodig, een `dragend` toe.

- Het dragenter event geeft aan of het drop target element de drop toestaat of niet.
- Het dragover event geeft aan welke feedback de gebruiker zal zien. Door het `dropEffect` attribute te geven.
- Het drop event zorgt voor de drop operatie op het target element.
- `dragend` kan gebruikt worden om bijvoorbeeld het orginele element te verwijderen.
