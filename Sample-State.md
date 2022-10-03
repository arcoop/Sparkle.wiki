```js
{
    entities: {
      quizzes: {
          1: {
            id: 1,
            title: "What Does Each Letter of SPIREG Stand for?",
            description: "can you name all 6 words in under 1 minute?",
            category: "Computer Science",
            creatorID: 6
          },
      },
      comments: {
         1: {
           id: 1,
           body: "incredible quiz. everyone should take this.",
           quizId: 1,
           commenterId: 5
         }, 
         11: {
           id: 11,
           body: "a bit too easy. looking for something more challenging.",
           quizId: 1,
           commenterId: 9

      },
      users: {
         2: {
           id: 2,
           username: "quizzes4life"
         },
         5: {
           id: 5,
           username: "quiz_queen200",
           imageURL: "https://cdn.pixabay.com/photo/2014/04/03/11/58/crown-312734_1280.png"
         },
         6: {
           id: 6,
           username: "railsnerd100",
           imageURL: "https://cdn.pixabay.com/photo/2014/09/20/13/52/board-453758_1280.jpg"
         },
         9: {
           id: 9,
           username:" trivial_pursuer",
           imageURL: "https://media.istockphoto.com/photos/trivia-picture-id835649938?s=612x612"
         }
      },

    },
    ui: {
    },
    errors: {
         login: ["Incorrect username/password combination"],
         commentsForm: ["Comment body cannot be blank"]
    },
    session: { currentUserId: 2}
}




