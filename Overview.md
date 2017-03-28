Our app used AngularJS on the front end with BootStrap for styling.  The server is running using nodejs with express.  The database is using PostgreSQL with Sequelize as the ORM.  

The root of our file structure begins with the folder entitled ‘stackets’.

Within the root directory, there are the following folders:

1 - **client:**  All client side related files exist within this folder.  This folder contains: 
* **css:** A folder for saving our stylesheets.
* **img:** A folder for saving images used in the site, however we used no images.
* **js:** A folder where all angular front-end controllers are saved.
* **partials:** A folder where all the html front-end partials are saved.
* **index.html:**  this is the main index.html page which references all the partials and front-end controllers.


2 - **server:** 
* server.js: Initializes express server and serves static client files. Includes a "closeServer" function for the jasmine test suite to use
* **config**: Contains the database file for Sequelize and the routes.js for GET/POST request routing. Routes also redirect users to the home page when an invalid search page is entered, which was necessary since we are using HTML5 mode for the URL (no # or ! for angular sites)
* **controllers**: Each type of route (e.g. snippets, tags, topics...) is put into a separate controller file, and imported into routes.js

3 - **spec:**
* This contains the basic test suite outline for the SERVER side code. The test cases were not updated towards the end of the development period, so there is only one test failing which references that a table is not related to another table.

4 - **docs:**
* All files in this folder contain resources and documents that were found relating to this project. This includes original mockup drawings for the original planning phase

5 - **snippetData:**
* **seeder.js**: The main file that will allow you to reset your database by dropping tables, re-creating them, and populating them with default data again
* (other files): These *.json files were just a template for each of our project contributors to have our own file space when coming up with real ideas to add sample snippets to our website.

6 - **other files:**
* **Procfile**: When deploying to heroku, this procfile will automatically run server.js to initialize the databases.
