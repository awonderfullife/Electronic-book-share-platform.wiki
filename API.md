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
  "book": [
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
  "download_times": 999,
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
| score    | int    | required |

**Response**
```
Status: 200
```

### Try to purchase EBook
```
GET /api/v1/purchase_verify
```
**Params**

| name | type   | notes    |
|------|--------|----------|
| id   | string | required |

**Response**

One can purchase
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

### Purchase an EBook
```
GET /api/v1/purchase
```

Same as `/api/v1/purchase_verify`

用户在点击购买到确认购买的过程中可能购买了其他电子书导致积分不足，或者登出，
因此在购买前仍需重新验证。

### Whether the user has purchased an EBook
```
GET /api/v1/purchased
```

**Params**

| name | type   | notes    |
|------|--------|----------|
| id   | string | required |

**Response**

Yes
```
Status: 200

json
{
  "purchased": true,
}
```

No
```
Status: 200

json
{
  "purchased": false,
}
```
