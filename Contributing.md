# Contributing

## Getting Started

1. Fork the [repo](https://github.com/hrr22-andromeda/stackets)
2. Install PostgreSQL if it is not already installed. 
   * Mac
      - Install PostgreSQL using [Homebrew](https://brew.sh/) with the command `brew install postgres` 
      - Use [the official installer found here](https://www.postgresql.org/download/macosx/) 
   * Windows
      - Use the [official installer found here](https://www.postgresql.org/download/windows/)
   *  Other OS
      - See the official PostgreSQL site for [installers and instructions](https://www.postgresql.org/download/).
3. Start your PostgreSQL database
4. Create a PostgreSQL database named `stackets` with no password
5. Create an environment variable called `POSTGRES_USER` on your local computer and populate it with your database username.
6. Install [nodemon](https://www.npmjs.com/package/nodemon) globally if it is not already installed using the command `npm install -g nodemon`
7. Install application dependencies using the command `npm install` from the root project directory in the terminal.
8. Seed the database using the command `node snippetData/seeder.js` from the root project directory in the terminal.
9. Run the application using the command `npm start` from the root project directory in the terminal.
10. Navigate to the application running locally using the URL [http://localhost:3000](http://localhost:3000)

