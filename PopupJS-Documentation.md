```js
const info = {
    title: '', // Title of popup
    text: '', // Description text
    yes: '', // Text for the yes button
    no: '', // Text for the no button
    html: '' // HTML for the popup when type === 'custom'
},
events = {
    yes() {
        // This is run when the info.yes button is pressed
    },
    no() {
        // This is run when the info.no button is pressed
    }
},
type = 'confirm'; // Can be 'prompt', 'confirm' or 'custom'. Custom allows you to add your own html easily.
const myPopup = new Popup(type,info,events);
// API
myPopup.open(); // Opens the popup
myPopup.close(); // Closes the popup
myPopup.addClass(); // Add a class to the popup
myPopup.input; // The input element for popups with type === 'prompt'
myPopup.active = false; // Set to true when myPopup.open is ran and false when myPopup.close is run.
myPopup.type // The type of the popup
myPopyp.el // The popup HTML element
```