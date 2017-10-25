# Sample State

```js

{
  entities: {

    users: {

      1: {
        id: 1,
        email: "abc@gmail.com",
        notebooksIds: [1, 2],
      },
      2: {
        id: 2,
        email: "hihihi@yahoo.com",
        notebooksIds: [10, 11],
      },

    }, //close users

    notebooks: {

      1: {
        id: 1,
        bookTitle: "Redux",
        noteIds: [7, 8],
        userId: 1,
      },
      2: {
        id: 2,
        booktitle: "Hashmaps",
        noteIds: [],
        userId: 1
      },
      10: {
        id: 10,
        bookTitle: "Cookies",
        noteIds: [20],
        userId: 2,
      },
      11: {
        id: 11,
        booktitle: "Pancakes",
        noteIds: [21],
        userId: 2,
      },

    }, //close notebooks

    notes: {

      7: {
        id: 7,
        noteTitle: "Providers",
        body: "Providers can provide a store!",
        notebookId: 1,
        tagIds: [100],
        userId: 1,
        createdAt: "YY:MM:DD:HH:MM:SS",
        updatedAt: "YY:MM:DD:HH:MM:SS",
      },
      8: {
        id: 8,
        noteTItle: "Connect",
        body: "Connect things to the store!",
        notebookId: 1,
        tagIds: [],
        userId: 1,
        createdAt: "YY:MM:DD:HH:MM:SS",
        updatedAt: "YY:MM:DD:HH:MM:SS",
      },
      20: {
        id: 20,
        noteTitle: "Chocolate Chip",
        body: "An American classic!",
        notebookId: 10,
        tagIds: [],
        userId: 2,
        createdAt: "YY:MM:DD:HH:MM:SS",
        updatedAt: "YY:MM:DD:HH:MM:SS",
      },
      21: {
        id: 21,
        noteTItle: "Blueberry",
        body: "All the way!",
        notebookId: 21,
        tagIds: [200],
        userId: 2,
        createdAt: "YY:MM:DD:HH:MM:SS",
        updatedAt: "YY:MM:DD:HH:MM:SS",
      },

    },//close notes

    tags: {

      100: {
        id: 100,
        tagBody: "Providers",
        noteIds: [7],
        userId: 1,
      },
      200: {
        id: 200,
        tagBody: "berries",
        noteIds: [21],
        userId: 2,
      },

    }, //cose tags

  }, //close entities

  ui: {

    sideBars: true/false,
    fullEditor: true/false,
    notebookSelector: true/false
    notesOrder: {"dateCreatedOldest": true/false, "dateCreatedNewest": true/false, "dateUpdatedOldest": true/false, "dateUpdatedNewest": true/false, "titleAsc": true/fase, "titleDesc": true/false},
    NewAndDeleteForm: true/false

  }, //close ui

  errors: {

    login: ["invalid username/password combination"],
    signup: ["password can't be blank"],
    notebook: ["title must be unique"],
    tag: ["tag already exists"],
  }

  session: {

    currentUser: {
      id: 60,
      email: "abc@gmail.com",
    }

  }, //close session

}

```
