# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `Homepage` (AuthRoute)
  + `App` (ProtectedRoute)
    + `SideNav`
    + `NotesNav`
    + `Editor`

## Homepage
+ State: `session`
+ Components
  + `HomeHeader`
  + `HomeContent`
  + `SessionFormContainer` + `SessionForm` (for signup)
  + `HomeFooter`
    + `OtherLinksNav`
    + `SocialMediaNav`
    + `CopyrightBar`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` + `/#/signup`
  + State: `errors.login`, `errors.signup`
  + Dispatch: `createSession`, `createUser`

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
  + Route:
    + `/#/notes`
    + `/#/notes/:id`
    + `/#/notebooks/:notebookId/:noteId`
    + `/#/taggednotes/:tagId/:noteId`
  + State: `entities.notes`, `entities.notebooks[:notebookId]`, `entities.tags[:tagId]`, `ui.notesOrder`, `ui.fullEditor`
  + Dispatch: `fetchNotes`
  + Components:
    + `NotesIndexItem`
      + State: `entities.notes[:noteId]`
      + Dispatch: `deleteNote`

## NoteForm
+ `NoteFormContainer` + `NoteForm`
  + Route:
    + `/#/notes/new`
    + `/#/notes/:id`
    + `/#/notebooks/:notebookId/:noteId`
    + `/#/taggednotes/:tagId/:noteId`
  + State: `entities.notes[:noteId]`, `entities.tags`, `entities.notebooks`, `ui.fullEditor`, `ui.notebookSelector`
  + Dispatch: `fetchNote`, `createNote`, `updateNote`, `createTag`, `createTagging`, `fetchNotebooks`, `fetchTags`

## NotebookMenu (modal)
+ `NotebookMenuContainer` + `SideMenu`
+ State: `ui.sidebars`, `ui.forms`, `entities.notebooks`
+ Dispatch: `fetchNotebooks`
+ Components:
  + `SideMenuItem`
    + State: `entities.notebook[:notebookId]`, `ui.sidebars`, `ui.forms`
    + Components:
      + `NotebookFormContainer` + `NewAndDeleteForm`
        + State: `ui.forms`, `ui.sidebars`, `entities.notebooks` `errors.notebook`
        + Dispatch: `createNotebook`, `deleteNotebook`

## TagMenu (modal)
+ `TagMenuContainer` + `SideMenu`
+ State: `ui.sidebars`, `entities.tags`
+ Dispatch: `fetchTags`, `deleteTag`
+ Components:
  + `SideMenuItem`
    + State: `entities.tags[:tagId]`, `ui.sidebars`, `ui.forms`
    + Components:
      + `TagFormContainer` + `NewAndDeleteForm`
        + State: `ui.forms`, `ui.sidebars`, `entities.tags`, `errors.tag`
        + Dispatch: `createTag`, `createTag`
