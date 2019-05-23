```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "lbird",
        notebookIds: [2, 8],
      },
      2: {
        id: 2,
        username: "sbarkley26",
        notebookIds: [4, 26],
      }
    },
    notebooks: {
      2: {
        id: 2,
        name: "Celtic's Plays",
        author: "Larry Bird"
      },        
      26: {
        id: 26,
        username: "NY Football Giants RB playbook",
        author: "Saquon Barkley"
      },
      4: {
        id: 4,
        username: "My favorite recipes",
        author: "Saquon Barkley"
      }
    },
    notes: {
      4: {
        note_id: 4,
        notebookId: 26,
        title: "Outside Run Plays",
        body: "Play 1, Play 2, Play 3"
      },
      7: {
        note_id: 7,
        notebookId: 2,
        title: "What is my name",
        body: "My name is Larry Bird."
      },
      10: {
        note_id: 10,
        notebookId: 26,
        title: "Best team in the NFL?",
        body: "Clearly the New York Football Giants"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    notebook: ["Notebook name cannot be blank"],
    notes: ["Note requires a body"]
  },
  session: { currentUserId: 2 }
}
```