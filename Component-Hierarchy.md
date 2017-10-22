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
    + `CopyrightBar`
+ State: `session`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` + `/#/signup`
  + State: `errors.login` + `errors.signup`
  + Dispatch: `createSession` + `createUser`

## SideNav
+ `SideNav`
  + Route:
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
  + Route:
    + `/#/notes`
    + `/#/notes/:id`
    + `/#/notebooks/:notebookId/:noteId`
    + `/#/taggednotes/:tagId/:noteId`
  + State: `entities.notes`, `entities.notebooks[:notebookId]`, `entities.tags[:tagId]`, `ui.notesOrder`, `ui.fullEditor`
  + Dispatch: `fetchNotes`

## NoteForm
+ `NoteFormContainer` + `NoteForm`
  + Route:
    + `/#/notes/new`
    + `/#/notes/:id`
    + `/#/notebooks/:notebookId/:noteId`
    + `/#/taggednotes/:tagId/:noteId`
  + State: `entities.notes[:noteId]`, `entities.tags`, `entities.notebooks`, `ui.fullEditor`, `ui.notebookSelector`
  + Dispatch: `fetchNote`, `createNote`, `updateNote`, `createTag`, `createTagging`, `fetchNotebooks`, `fetchTags`

## NotebookForm (modal)
+ `NotebookFormContainer` + `newAndDeleteForm`
  + State: `ui.forms`, `entities.notebooks` `errors.notebook`
  + Dispatch: `createNotebook`, `deleteNotebook`

## TagForm (modal)
+ `TagFormContainer` + `newAndDeleteForm`
  + State: `ui.forms`, `entities.tags`, `errors.tag`
  + Dispatch: `createTag`, `createTag`

## NotebookMenu (modal)
+ `NotebookMenuContainer` + `SideMenu`
  + Components:
    + `MenuItem`
    + State: `entities.notebook[:notebookId]`
    + Dispatch: `deleteNotebook`
  + State: `ui.sidebars`, `entities.notebooks`
  + Dispatch: `fetchNotebooks`, `deleteNotebook`

## TagMenu (modal)
+ `TagMenuContainer` + `SideMenu`
  + Components:
    + `MenuItem`
    + State: `entities.tags[:tagId]`
    + Dispatch: `deleteTag`
  + State: `ui.sidebars`, `entities.tags`
  + Dispatch: `fetchTags`, `deleteTag`
