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
* server.js
* * Initializes express server and serves static client files. Includes a "closeServer" function for the jasmine test suite to use
* **config**
* **controllers**

3 - **spec:**


4 - **docs:**


5 - **snippetData:**


6 - **other files:**

