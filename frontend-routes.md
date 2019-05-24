## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `LeftNavPane`
      + (main component goes here)

The following routes, defined in `App`, will render components to the right of `LeftNavPane`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/allnotes`
  + `AllNotesIndex`
    + `NewNoteForm`
+ `/notebooks`
  + `NotebookListComponent
    + `NotebookListItem`
    + `NewNoteForm`
  + `Notebook`
    + `NotebookNoteList`
      + `NoteListItem`
      + `NewNoteForm`
+ `/tags`
  + `TagList`
    + `TagListItem`
