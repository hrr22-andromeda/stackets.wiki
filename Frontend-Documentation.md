Our client-side tech stack includes the following resources/libraries:

* [AngularJS 1.6.x](https://angularjs.org/)
* [Angular-UI-Router](https://www.npmjs.com/package/angular-ui-router)
* [Ace Editor](https://ace.c9.io/#nav=about) (Theme: Cobalt)
* [Angular-UI-Ace](https://www.npmjs.com/package/angular-ui-ace)
* [Bootstrap 3.x](http://getbootstrap.com/)
* [Bootswatch Theme](http://bootswatch.com)

The `app.js` file documents the modules and `ui.router` views. 

## Angular Modules, Directives and Controllers

```
angular.module('stackets', [
  'stackets.services',
  'stackets.searchBar',
  'stackets.searchResults',
  'stackets.home',
  'stackets.about',
  'stackets.view',
  'stackets.popularSnippets',
  'stackets.recentSnippets',
  'stackets.addSnippet',
  'stackets.featuredSnippet',
  'ui.router',
  'ui.ace'
])
```

* `client/js/services/services.js` - Contains client-side functions for HTTP GET and POST requests.
* `client/js/controllers/SearchBarController.js` - Passes search query to the `search-results` state in `$scope.search`
* `client/js/controllers/SearchResultsController.js` - Calls the `Snippets.getAllSnippets()` function. Associates the search query parameter with `$scope.search`
* `client/js/controllers/AboutController.js` - No content
* `client/js/controllers/ViewSnippetController.js` - Contains functions required to load snippet data into a page.
* `client/js/controllers/PopularSnippetsController.js` - No content. For future use.
* `client/js/controllers/RecentSnippetsController.js` - 
* `client/js/controllers/AddSnippetController.js` - 
* `client/js/controllers/FeaturedSnippetController.js` - 

## Angular UI.Router Views

Each view consists of an HTML partial and an Angular Controller. Each major view is appended to the `$stateProvider`. For example, the home page consists of the following modular views:

* **Home View:** This includes the _jumbotron_/page header area
* **Recent Snippets View:** This includes the Recent Snippets header and table in the lower left
* **Featured Snippet View:** This includes the Featured Snippet header and source in the lower right
* **Search Bar View:** This includes the search bar in the center of the page

The Angular UI.Router code that creates the `home` state, path, and views is as follows:

```
.state('home', {
      name: 'home',
      url: '/',
      views: {
        'homeView': {
          controller: 'HomeController',
          templateUrl: '../partials/home.html'
        },
        'recentSnippetsView': {
          controller: 'RecentSnippetsController',
          templateUrl: '../partials/recent-snippets.html'
        },
        'featuredSnippetView': {
          controller: 'FeaturedSnippetController',
          templateUrl: '../partials/featured-snippet.html'
        },
        'searchBarView': {
          controller: 'SearchBarController',
          templateUrl: '../partials/search-bar.html'
        }
      }
    })
```

To link between views in the HTML source, you use an anchor tag with the `ui-sref` attribute. An example of this can be found in the navigation bar on lines 21-28 of the index.html file:

```
            <ul class="nav navbar-nav">
              <li><a ui-sref="home">Home</a></li>
              <li><a ui-sref="about">About</a></li>
              <li><a ui-sref="search">Search</a></li>
              <li><a ui-sref="add">Add a Snippet</a></li>
            </ul>
          </nav>
```