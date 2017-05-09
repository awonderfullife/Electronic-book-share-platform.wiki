# API specification
Fake RESTful API, session-based authentication.

You can use [this](http://www.tablesgenerator.com/markdown_tables) to generate markdown table and [this](https://jsonformatter.org) to format json.

## User
All info related to the currently signed in user.

### Fetch the currently logged in user
```
GET /api/v1/user
```
**Response**
```
Status: 200

json
{
  "name": "BENCHMARK",
  "email": "benchmark@example.com",
  "phone": "12345678901"
  "score": 10000,
}
```

### Update user information
```
POST /api/v1/user
```
**Data**

| name     | type   | notes    |
|----------|--------|----------|
| username | string | required |
| phone    | string | required |
| email    | string | required |

**Response**
```
Status: 200
```

## EBook

### Fetch EBook list with some constraints
```
GET /api/v1/list
```
**Params**

| name       | type    | notes    |
|------------|---------|----------|
| name       | string  | optional |
| catagory   | string  | optional |
| sortby     | string  | optional |
| score_low  | integer | optional |
| score_high | integer | optional |
| page       | integer | required |

**Response**
```
Status: 200

json
{
  "total_pages": 10,
  "this_page": [
    {
      "name": "软件工程",
      "id": "1234566",
      "img_url": "http://placehold.it/350x150",
      "score": 100,
      "uploader": "admin",
      "created_at": "2017-05-06T13:28:03",
      "updated_at": "2017-05-07T07:47:03"
    }
  ]
}
```

### Get EBook info
```
GET /api/v1/ebook
```
**Params**

| name | type   | notes    |
|------|--------|----------|
| id   | string | required |

**Response**
```
Status: 200

json
{
  "name": "软件工程",
  "score": 100,
  "rate": 5,
  "description": "blah",
  "download_time": 999,
  "author": "jian cao",
  "catagory": "computer science",
  "img_url": "http://placehold.it/350x150",
  "uploader": "admin",
  "created_at": "2017-05-06T13:28:03",
  "updated_at": "2017-05-07T07:47:03"
}
```

### Update an EBook
```
POST /api/v1/ebook
```

**Data**

| name     | type   | notes    |
|----------|--------|----------|
| name     | string | required |
| catagory | string | required |
| notes    | string | required |
| score    | int    | required |

**Response**
```
Status: 200
```

### Try to download EBook
```
GET /api/v1/download_verify
```
**Params**

| name | type   | notes    |
|------|--------|----------|
| id   | string | required |

**Response**

One can download
```
Status: 200

json
{
  "current_score": 100,
}
```

Not logged in
```
Status: 400
```

Need more score
```
Status: 500

json
{
  "current_score": 100,
}
```
