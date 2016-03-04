Speech synthesis.

Adds the following actions:

- `say text [option value]`    
    Speak text with system speech synthesis. Not available in Edge.   
    `text: string` content to be said, wrapped with quotes.   
    `option` voice settings, followed by its value. One or more of:
      + `volume` 0 to 1. Default to 1.
      + `rate` 0.1 to 10. Default to 1.
      + `pitch` 0 to 2. Default to 0.
      + `lang` language. Default to en-US.