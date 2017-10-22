# Sample State


`{`
 `entities: {`
   `users: {`
     `1: {`
       `username: 'benb',`
       `savedRecipeIds: [101, 230, 781],`
       `markedCookedRecipeIds [11,14,98]`
     `},`
   `},`
   `authors: {`
     `1: {`
       `id: 1,`
       `name: 'Mark Bittman',`
       `authoredRecipeIds: [22,18,30,70,21,57,180,279,589],`
     `},`
     `2: {`
       `id: 2,`
       `name: 'Melissa Clark',`
       `authoredRecipeIds: [45,233,456,467, 499]`
     `},`
   `},`
   `recipes: {`
     `1: {`
       `id: 1,`
       `title: 'Pasta With Green Beans And Potatoes With Pesto',`
       `authorId: 1,`
       `yield: 4,`
       `minuteTime: 30,`
       `description: 'The most elegant pasta dish that Italian cooks have ever invented is astonishingly simple to make, especially when pe...',`
       `ingredients: ['2 cups packed tender young basil leaves', '1/4 cup pine nuts', '1 teaspoon salt....'],`
       `steps: ['Make pesto: in bowl of food processor, add basil, pine nuts, salt and garlic. Pulse until mixture is coarse and gr...', "Lorum Ipsumm..."],`
       `numRatings: 108,`
       `overallRating: 4.5,`
       `tags: ['Italian', 'Basil', 'Pasta'],`
     `},`
   `},`
   `comments: {`
     `1: {`
       `user_id: 2,`
       `recipe_id, 1,`
       `body: 'This was gross',`
       `numLikes: 47`
     `}`
   `},`
   `collections: {`
     `1: {`
       `title: 'Diwali',`
       `description: 'traditional and modern delights for the Indian festival',`
       `recipeIds: [34,56,70,22]`
     `},`
   `},`
 `}`
 `errors: {`
   `session: [],`
   `recipes: [],`
 `}`
 `session: {`
   `current_user: null`

 `}`
 `ui: {`
   `modals: [login],`
   `dropdown: [settings, search],`
 `}`
`}`
