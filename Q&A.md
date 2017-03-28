**How do you start the app?**
1. Go to the root directory ('stackets')
2. run `node server/server.js` or run `nodemon server/server.js` or run `npm start`

***


**How do you reseed the data in the database?**
1. Go to the root directory ('stackets')
2. run `node snippetData/seeder.js`

***


**How do you connect with the database?**
1. Open a terminal window
2. type `psql stackets -U <username>` where username is the name of the local user on the machine.

***


**How do you reseed the data in the database on heroku?**
1. Open a terminal window
2. type `heroku run 'node snippetData/seeder.js'`

***
