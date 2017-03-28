Our client-side tech stack includes the following resources/libraries:

* [AngularJS 1.6.x](https://angularjs.org/)
* [Angular-UI-Router](https://www.npmjs.com/package/angular-ui-router)
* [Ace Editor](https://ace.c9.io/#nav=about) (Theme: Cobalt)
* [Angular-UI-Ace](https://www.npmjs.com/package/angular-ui-ace)
* [Bootstrap 3.x](http://getbootstrap.com/)
* [Bootswatch Theme](http://bootswatch.com)

The `app.js` file documents the modules and `ui.router` views. Each view consists of an HTML partial and an Angular Controller. Each major view is appended to the `$stateProvider`. For example, the home page consists of the following modular views:

* **Home View:** This includes the _jumbotron_/page header area
* **Recent Snippets View:** This includes the Recent Snippets header and table in the lower left
* **Featured Snippet View:** This includes the Featured Snippet header and source in the lower right
* **Search Bar View:** This includes the search bar in the center of the page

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