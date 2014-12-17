_Pre-release documentation_
***

**Module name**: sfLibrariesService

**JavaScript file**: /Services/sf-libraries-service.js

## sfImageService

The service provides [CRUD] (http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) functionality for Sitefinity Image and Album entities.

Members:

### upload

Uploads a new image to Sitefinity Images module.

### get

Retrieves a single image or album.

### query(options)

Retrieves a collection of images and albums that have been published (the items that have _Visible_ property set to true and _Status_ property set to Live).

_options_ object is passed to defined the query. It has following properties:

* **skip** : The number of items to skip before taking them in resulting data set; default is 0
* **take** : The maximum number of items to take in resulting data set; default is 20
* **filter** : The filter expression to apply when querying; default is null. It can be either a string or a named filter object. The supported named filters are:
 * **all** : Returns all publicly visible items with no other filter
 * **recent** : Returns the last 50 published items
 * **mine** : Returns only items that are owned by current user

_Using a not supported named filter will throw an error._

* **sort** : The sort expression to apply when querying; default is null. It can be either a string or a named sort object. The supported names sort expressions are:
 * **newUploadedFirst** : Orders items by DateCreated in descending order
 * **newModifiedFirst** : Orders item by LastModified in descending order
 * **titleAtoZ** : Orders items by Title in ascending order
 * **titleZtoA** : Orders items by Title in descending order

_Using a not supported named sort expression will throw an error._

* **parentLibrary** : The parent library within which to query; by default it is null, so it won't be taken into account

The function is returning a promise. If successfully resolved, the success delegate will receive a following object:

* **Context** : String dictionary with additional information about the collection.
* **IsGeneric** : True if collection contains generic items (on the server side); otherwise false.
* **Items** : An array of images and albums represented by Sitefinity Content object.
* **TotalCount** : Total number of items matching the query (filter and parentLibrary settings), while ignoring the paging settings.

Examples: 

**Querying with string filter**

```JavaScript
// will return only items with Title 'Hello world'
var promise = sfImageService.query({
  filter: 'Title = "Hello world"'
});
```

**Querying with named filter**

```JavaScript
// will return the last 50 published items
var promiseRecent = sfImageService.query({
  filter: {
    name: 'recent'
  }
});

// will return items that belong to the current user
var promiseMine = sfImageService.query({
  filter: {
    name: 'mine'
  }
});

```

**Querying with string sort expression**

```JavaScript
// will return items in ascending order of Width property 
var promise = sfImageService.query({
  sort: 'Width ASC'
});
```

**Querying with named sort expression**

```JavaScript
// will return items ordered by DateCreted in descending order
var promiseUploadedFirst = sfImageService.query({
  sort: {
    name: 'newUploadedFirst'
  }
});

// will return items ordered by LastModified in descending order
var promiseModifiedFirst = sfImageService.query({
  sort: {
    name: 'newModifiedFirst'
  }
});

// will return items ordered by Title in ascending order
var promiseAtoZ = sfImageService.query({
  sort: {
    name: 'titleAtoZ'
  }
});

// will return items ordered by Title in descending order
var promiseZtoA = sfImageService.query({
  sort: {
    name: 'titleZtoA'
  }
});

```