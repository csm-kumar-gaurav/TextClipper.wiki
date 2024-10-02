# Project Overview

Welcome to the TextClipper wiki!

## Functional Implementation:

1. HTML Design Skelton
    - Set webpage header text 
        * header-text>: "Copy Text to Clipboard"
    - Place text field placeholder for input texts
        * input-field>: default text - "copy me!"
    - Set a button element; clicking which input text get copied over clipboard
        * button>: default text - "copy"
        * : on event success, text change to (timeout in 02 sec) - "copied" 
    - Place text display field placeholder to paste output 
        * text-area>: to paste clipboard contents
          
2. CSS Styling
    - apply the box-sizing property 
        * to all elements of the page 
    - style "body" selector 
        * to center the content of the page and ensure that it takes up the full width of the viewport. 
    - style "container" selector 
        * to hold the page content
    - style "h1" selector 
        * for the main heading of the page. Also, apply "@media" rules to the page when the screen width is less than or equal to 768 pixels.
    - style "input", "button", and "textarea" selectors 
        * for form elements like input fields and button
    - apply "success" class 
        * to changes the background color of the button when an action is successful
  
3. JavaScript Event Handling 
    - Attach "addEventListener" method on "copyButton" element to listen below "click" events
        * "copyText" element to select text inputs
        * "document" object to "copy" selected text to clipboard
        * "copyButton" element to toggle the "success" event and change button text from "Copy" to "Copied"
        * setTimeout method waits for two seconds and then toggle the "success" event and change back the button text to "Copy"




