```js
{
  entities: {
    users: {
      2: {
        id: 2,
        username: "sbarkley26",
        notebookIds: [4, 26],
      }
    },
    notebooks: {      
      26: {
        id: 26,
        username: "NY Football Giants RB playbook",
        author_id: 2,
        note_ids: [4, 10]
      },
      4: {
        id: 4,
        username: "My favorite recipes",
        author_id: 2,
        note_ids: [7]
      }
    },
    notes: {
      4: {
        note_id: 4,
        notebookId: 26,
        title: "Outside Run Plays",
        body: "Play 1, Play 2, Play 3",
        tag_ids: [2, 12],
        updated_at: '2/20/2019 4:30pm EST'
      },
      7: {
        note_id: 7,
        notebookId: 4,
        title: "How to make shepherds pie",
        body: "steps to make shepherds pie go here",
        tag_ids: [8, 12],
        updated_at: '8/21/2019 3:11pm EST'
      },
      10: {
        note_id: 10,
        notebookId: 26,
        title: "Best team in the NFL?",
        body: "Clearly the New York Football Giants",
        tag_ids: [2, 12],
        updated_at: '12/18/2018 11:34am EST'
      }
    },
    tags: {
        2: {
          id: 2
          name: 'football'
        },
        8: {
          id: 8
          name: 'food'
        },
        12: {
          id: 12
          name: 'things I enjoy'
        }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    notebook: ["Notebook name cannot be blank"],
    notes: ["Note requires a body"],
    tags: ["Tag must have a name"]
  },
  session: { currentUserId: 2 }
}
```