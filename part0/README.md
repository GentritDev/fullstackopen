
# Full Stack Open – Part 0

## 0.1 HTML
Completed the HTML tutorial.

## 0.2 CSS
Completed the CSS tutorial.

## 0.3 HTML Forms
Completed the HTML Forms tutorial.

## 0.4 New note diagram

```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: POST /exampleapp/new_note
    activate server
    Note right of server: Server saves the note
    server-->>browser: HTTP 302 Redirect
    deactivate server

    browser->>server: GET /exampleapp/notes
    activate server
    server-->>browser: HTML document
    deactivate server

    browser->>server: GET /exampleapp/main.css
    activate server
    server-->>browser: CSS file
    deactivate server

    browser->>server: GET /exampleapp/main.js
    activate server
    server-->>browser: JavaScript file
    deactivate server

    browser->>server: GET /exampleapp/data.json
    activate server
    server-->>browser: Updated notes as JSON
    deactivate server

    Note right of browser: Browser renders the updated notes
```

## 0.5 Single Page App diagram

```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: GET /exampleapp/spa
    activate server
    server-->>browser: HTML document
    deactivate server

    browser->>server: GET /exampleapp/main.css
    activate server
    server-->>browser: CSS file
    deactivate server

    browser->>server: GET /exampleapp/spa.js
    activate server
    server-->>browser: JavaScript file
    deactivate server

    browser->>server: GET /exampleapp/data.json
    activate server
    server-->>browser: Notes as JSON
    deactivate server

    Note right of browser: JavaScript renders notes using the DOM
```

## 0.6 New note in Single Page App

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User creates a new note

    Note right of browser: JavaScript prevents default form submission
    Note right of browser: JavaScript adds the note to the local array
    Note right of browser: Browser updates the displayed notes

    browser->>server: POST /exampleapp/new_note_spa (JSON)
    activate server
    Note right of server: Server saves the note
    server-->>browser: HTTP 201 Created
    deactivate server

    Note right of browser: No page reload is needed
```