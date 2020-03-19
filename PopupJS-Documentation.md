```js
const info = { // Required
    title: '', // Title of popup (required if type != custom)
    text: '', // Description text (optional)
    yes: '', // Text for the yes button (required if type != custom)
    no: '', // Text for the no button (required if type != custom)
    html: '' // HTML for the popup when type === 'custom'
},
events = { // required if type != custom
    yes() {
        // This is run when the info.yes button is pressed
    },
    no() {
        // This is run when the info.no button is pressed
    }
},
type = 'confirm'; // Can be 'prompt', 'confirm' or 'custom'.  Custom allows you to add your own html easily. (required)
const myPopup = new Popup(type,info,events);
// API
myPopup.open(); // Opens the popup
myPopup.close({closeOverlay:false}); // Closes the popup. Optional object argument for keeping the background overlay.
                                     // Useful if you want popups one after the other.
myPopup.addClass(); // Add a class to the popup
myPopup.input; // The input element for popups with type === 'prompt'
myPopup.active = false; // Set to true when myPopup.open is ran and false when myPopup.close is run.
myPopup.type // The type of the popup
myPopup.el // The popup HTML element
```