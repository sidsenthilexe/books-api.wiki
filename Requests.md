## GET `/books`
Get a list of all books in the database.
### Response format
```
[
  {
    "author_id": 1,
    "id": 1,
    "title": "The Hobbit"
  },
  {
    "author_id": 2,
    "id": 2,
    "title": "I, Robot"
  }
]
```

## GET `/authors`
Get a list of all authors in the database.
### Response format
```
[
  {
    "id": 1,
    "name": "Tolkien"
  },
  {
    "id": 2,
    "name": "Asimov"
  }
]
```

## GET `\books\id`
Get the book corresponding to the given id
### Example
```
http://127.0.0.1:5000/books/1
```
### Response Format
```
{
  "author_id": 1,
  "id": 1,
  "title": "The Hobbit"
}
```