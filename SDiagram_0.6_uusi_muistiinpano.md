sequenceDiagram
    participant browser
    participant server
    
    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/new_note_spa   // payloadissa näkyy kirjoitettu data: Diu diu diu sekä päiväys.
    activate server
    server-->>browser: HTML document            
    deactivate server
    