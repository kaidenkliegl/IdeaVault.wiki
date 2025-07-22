# Redux State Overview

This is an example of how our Redux state will be structured.

We will keep our state **normalized**, storing all entities by their IDs for easy lookup and efficient updates. This approach helps keep our data consistent and simplifies CRUD operations across the app.





```js
{
  session: {
    user: {
      id: 1,
      firstName: "John",
      lastName: "Doe",
      email: "John.Doe@gmail.com",
      username: "JohnDoe112"
    }
  },

  notebooks: {
    byId: {
      1: {
        id: 1,
        title: "Math",
        created_at: "2025-07-01T10:00:00Z"
      },
      // more notebooks would be here...
    },
    allIds: [1 , ...more notebook IDs]
  },

  notes: {
    byId: {
      101: {
        id: 101,
        notebookId: 1,
        title: "Algebra Basics",
        body: "Content of the note...",
        tags: ["math", "algebra"],
        created_at: "2025-07-02T14:00:00Z"
        // other note metadata
      }
      // more notes would be here...
    },
    allIds: [1, ...more note IDs]
  },
 selectedNote: {
    id: 101,
    notebookId: 1,
    title: "Algebra Basics",
    body: "Content of the note...",
    tags: ["math", "algebra"],
    created_at: "2025-07-02T14:00:00Z"

  },

  tasks: {
    byId: {
      201: {
        id: 201,
        title: "Complete math homework",
        completed: false,
        due_date: "2025-07-08"
        // other task metadata
      }
      // more tasks would be here...
    },
    allIds: [201 , ...more task IDs]
  }
}