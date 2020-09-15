`{`
`entities: {  `
    `user: {  `
     `1: {  `
       `id: 1,`
       `username: gvwells,`
       `first name: Gaylynn,`
       `last name: Wells,`
       `gender: F,`
       `age: 32,`
       `email: gvwells@email.com,`
       `location: @40.6781078,-73.963494,`
       `workouts: [1,3],`
       `routes created: [2]`
     `},`
     `2: {`
       `id: 2,`
       `username: A_Suri,`
       `first name: Arash `
       `last name: Afghahi`
       `gender: M,`
       `age: 32,`
       `email: arash.afghahi@email.com,`
       `location: @40.6781078,-73.963494,`
       `workouts: [2],`
       `routes created: [1]`
     `}`
   `},`
   `workouts: {`
     `1: {`
       `id: 1,`
       `author_id: 1,`
       `title: "date night bike ride", `
       `route id: (optional)`
     `},`
     `2: {`
       `id: 2,`
       `user_id: 2,`
       `title: "commute to work", `
       `route id: (optional)`
     `},`
     `3: {`
       `id: 3,`
       `user_id: 1,`
       `title: "sunday morning run", `
       `route id: 1`
     `}`
   `},`
   `routes: {`
     `1: {`
       `id: 1,`
       `user_id: 1,`
       `title: "prospect park loop", `
       `workouts: [1, 3]`
     `}`
   `}`
 `},`
 `ui: {`
     `loading: true/false`
     `night mode: true/false (though, I will be honest, I don't know what other things go in here) `
   `},`
 `errors: {`
     `login: ["Either your username or password is incorrect"],`
     `workout: ["You must title your workout"],`
   `},`
 `session: { currentUserId: 1 }`
 `}`