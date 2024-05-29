# This Wiki describes how the note app behavior and architectury.

## Version 1.0


Since the necessity of the project is attend an especific scenario, the development will be drive to it.

## Design

### The note app describe the functionality of the app where the user can store his notes, and manipulate then.

The image below describe how the notes will be presented to the user, allowing him to detail then in a single view just like de add view.

![allnotes](https://github.com/matheushenriquepvaz/notes-release-backend/assets/49080260/01e37395-a4c2-4d93-b947-30b2de43af37)

Each user has his own notes, that can only be created, seen, edited and deleted by him once he is logged in.

The view to add a note must be pretty simples, so the user can add quick notes. The view below is an example of the components that is important to this fase.

![adicionar-nota](https://github.com/matheushenriquepvaz/notes-release-backend/assets/49080260/ab7c48a7-9076-4122-a137-1e88d6238635)

## Frontend Development

    To develop this application, the web application is the model chosen, so the application can be served in any device that could have access to a web browser.

    The React tecnology is the one chosen due the high capacity of separate the visual itens in components, so the similar components can be reused in different places.
    All the system validations are included in a separated UX guide that can be accessed by any developer in the team.

## Data Model

    The note have 4 itens:
     
       * note_content char(200)  required
       * note_user char(200)     required
       * note_id number               required
       * note_date Date          required


    Each item is better described at the database columns comments.

## Backend (API)

    The backend to support this layout will be built in Java Springboot due the process of controll the access to routes, return of the elements in JSON format, and the application can be easily inserted in a Cloud environment, so the maintenance can be more pratical.

    1. The notes are provided by calling the URL and passing as parameter the JWT (JSON web Token), wich can identify the user
    2. To save the note, the request must contain de JWT and 2 of the itens described in section Data Model (note_content, note_id).
    3. The default URL to access the notes are '/api/notes' to get all notes, and '/api/notes/:id' to retrieve a specific one.
    4. In the default notes URL the verbs GET, DELETE, POST and PATCH are available to manipulate the notes.

    The API will process the information of the notes, execute all the validations required to save and keep the data integrity, and store the notes in the database.
 