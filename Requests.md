_All requests use `http://books.sidsenthil.hackclub.app`_   
_Integers (\<int\>) do not use quotes, strings (\<str\>) must use double quotes_ 

## GET: `/help`
Returns a list of all requests

# Books
API requests relating to the 'books' list.

## GET: `/books`
Get the list of books

## GET: `/books/<id>`
Get information about a specific book by its id (must be an integer)

## POST: `/book-add`
Add a new book to the database.
### Format
```
[
  {
    "author_id": <int>,
    "title": <str>
  }
]
```

## PUT: `/book-modify/<id>`
Modify a specific book by its id (must be an integer)
### Format
```
{
  "author_id": <int>,
  "id": <int>,
  "title": <str>
}
```

## DELETE: `/book-delete/<id>`
Delete a specific book by its id (must be an integer)

# Authors
API requests relating to the 'authors' list.

## GET: `/authors`
Get the list of authors

## GET: `/authors/<id>`
Get information about a specific author their id (must be an integer)

## POST: `/author-add`
Add a new author to the database.
### Format
```
[
  {
    "name": <str>
  }
]
```

## PUT: `/author-modify/<id>`
Modify a specific author by their id (must be an integer)
### Format
```
{
  "id": <int>,
  "name": <str>
}
```

## DELETE: `/author-delete/<id>`
Delete a specific author by their id (must be an integer)