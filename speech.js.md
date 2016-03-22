Speech synthesis and recognition. Supports **Chrome** only.

### Setup

Text to speech can be used anywhere.  

To use speech recognition, you must set up local web hosting and access the prototype via something like _http://localhost/my-prototype/index.html_.  Chrome will prompt user permission whenever the mic is requested. To avoid this, you need to set up the website to use SSL certificate and access the prototype using https. 

### Actions

- `say text [option value]`    
    Speak text with system speech synthesis. Not available in Edge.   
    `text: string` content to be said, wrapped with quotes.   
    `option` voice settings, followed by its value. One or more of:
      + `volume` 0 to 1. Default to 1.
      + `rate` 0.1 to 10. Default to 1.
      + `pitch` 0 to 2. Default to 0.
      + `lang` language. Default to en-US.
- `listen`  
    Start listening to microphone input.
- `said expression do something`  
    Check if the speech recognition result matches the given expression. If yes, proceed to execute an action.

### Triggers

- `Speaking`  
    The user is speaking. Invoked whenever speech recognition is updated. Event attributes:  
    + `text` the recognized result
    + `interim` the interim result (may change later)
    + `timeStamp` current time
- `Spoken`  
    The user is done speaking. Invoked when speech recognition ends. Event attributes:  
    + `text` the recognized result
    + `timeStamp` current time