# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `Homepage` (AuthRoute)
  + `App` (ProtectedRoute)
    + `SideNav`
    + `NotesNav`
    + `Editor`

## Homepage
+ Components
  + `HomeHeader`
  + `HomeContent`
  + `SessionFormContainer` + `SessionForm` (for signup)
  + `HomeFooter`
    + `OtherLinksNav`
    + `SocialMediaNav`
+ State: `session`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` + `/#/signup`
  + State: `errors.login` + `errors.signup`
  + Dispatch: `createSession` + `createUser`

## SideNav
+ `SideNav`
  + Routes:
    + `/notes`
    + `/notes/new`
    + `/notes/:id`
    + `/notebooks/:id`
    + `/notebooks/:notebookId/:noteId`
    + `/taggednotes/:tagId` `/taggednotes/:tagId/:noteId`
    + `/taggednotes/:tagId/:noteId`
  + logo, new note button, notes index button, notebooks index button, tags index button

## NoteNav
+ `NoteHeaderContainer` + `NoteNavHeader`
  + Route: `/#/notes` + `/#/notes/:noteId`
  + State: `entities.notebooks[:notebookId]`, `ui.notesOrder`, `ui.fullEditor`
  + Dispatch: `receiveNotesOrder`
+ `NotebookHeaderContainer` + `NotesNavHeader`
  + Route: `/#/notebooks/:notebookId` + `/#/notebooks/:notebookId/:noteId`
  + State: `entities.notebooks[:notebookId]`, `ui.notesOrder`, `ui.fullEditor`
  + Dispatch: `receiveNotesOrder`
+ `TagHeaderContainer` + `NotesNavHeader`
  + Route: `/#/taggednotes/:tagId` + `/#/taggednotes/:tagId/:noteId`
  + State: `entities.tags[:tagId]`, `ui.notesOrder`, `ui.fullEditor`
  + Dispatch: `receiveNotesOrder`

+ `NoteIndexContainer` + `NoteIndex`
  + Components:
    + `NotesIndexItem`
      + State: `entities.notes[:noteId]`
      + Dispatch: `deleteNote`
  + Routes:
    + `/#/notes`
    + `/#/notes/:id`
    + `/#/notebooks/:notebookId/:noteId`
    + `/#/taggednotes/:tagId/:noteId`
  + State: `entities.notes`, `entities.notebooks[:notebookId]`, `entities.tags[:tagId]`, `ui.notesOrder`, `ui.fullEditor`
  + Dispatch: `fetchNotes`

## NoteForm
+ `NoteFormContainer` + `NoteForm`
  + Routes:
    + `/#/notes/new`
    + `/#/notes/:id`
    + `/#/notebooks/:notebookId/:noteId`
    + `/#/taggednotes/:tagId/:noteId`
  + State: `entities.notes[:noteId]`, `entities.tags`, `entities.notebooks`, `ui.fullEditor`, `ui.notebookSelector`
  + Dispatch: `fetchNote`, `createNote`, `updateNote`, `createTag`, `createTagging`, `fetchNotebooks`, `fetchTags`

## NotebookForm (modal)
+ `NotebookFormContainer` + `NotebookForm`
  + state: `ui.forms`, `entities.notebooks` `errors.notebook`
  + dispatch: `createNotebook`

## TagForm (modal)
+ `TagFormContainer` + `TagForm`
  + state: `ui.forms`, `entities.tags`, `errors.tag`
  + dispatch: `createTag`

## NotebookMenu (modal)
+ `NotebookIndexContainer` + `NotebookIndex`
  + State: `ui.sidebars`, `entities.notebooks`
  + Dispatch: `fetchNotebooks`, `deleteNotebook`

## TagMenu (modal)
+ `NotebookIndexContainer` + `NotebookIndex`
  + State: `ui.sidebars`, `entities.tags`
  + Dispatch: `fetchTags`, `deleteTag`
