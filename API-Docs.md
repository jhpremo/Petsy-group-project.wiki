# Authentication Error

- Error response:

  - Status code: 401

  ```json
  {
    "message": "authentication required"
  }
  ```

# Authorization Error

- Error response:

  - Status code: 403

  ```json
  {
    "message": "Forbidden"
  }
  ```

# Session

# Items

### Get items

- Method: GET
- Route: /api/items
- Query parameters:
  - page
  - size
  - minPrice
  - maxPrice
  - keywords
  - sellerId
- Request body: none
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
      "items": [
        {
          "id": 1,
          "sellerId": 1,
          "name": "Pet Item",
          "avgShopRating": 4.75,
          "shopReviews": 500,
          "price": 10.25,
          "shopName": "MikesPetItems",
          "previewImageURL": "https://www.imageurl.com/image.jpeg"
        }
      ]
    }
    ```

### Get one items details by item id

- Method: GET
- Route: /api/items/:itemId
- Request body:
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
      "sellerId": 1,
      "name": "Pet Item",
      "shopName": "MikesPetItems",
      "price": 10.25,
      "avgShopRating": 4.75,
      "shopSales": 800,
      "description": "The finest pet item available",
      "shopReviews": 500,
      "itemReviews": 150,
      "imageURLs": [
        "https://www.imageurl.com/image.jpeg1",
        "https://www.imageurl.com/image.jpeg2",
        "https://www.imageurl.com/image.jpeg3",
        "https://www.imageurl.com/image.jpeg4"
      ]
    }
    ```

- Error Response:

  - Status code: 404
  - Body:

    ```json
    {
      "message": "Item could not be found"
    }
    ```

### Post an item

- Authentication required
- Method: POST
- Route: /api/items
- Request body:
  ```json
  {
    "name": "Pet Item",
    "price": 10.25,
    "description": "The finest pet item available"
  }
  ```
- Successful Response:

  - Status code: 201
  - Body:

    ```json
    {
      "id": 1,
      "sellerId": 1,
      "name": "Pet Item",
      "shopName": "MikesPetItems",
      "price": 10.25,
      "avgShopRating": 4.75,
      "shopSales": 800,
      "description": "The finest pet item available",
      "shopReviews": 500,
      "itemReviews": 150,
      "imageURLs": [
        "https://www.imageurl.com/image.jpeg1",
        "https://www.imageurl.com/image.jpeg2",
        "https://www.imageurl.com/image.jpeg3",
        "https://www.imageurl.com/image.jpeg4"
      ]
    }
    ```

- Error Response:

  - Status code: 400
  - Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "name": "Name must be be between 1 and 75 characters",
        "price": "Price must be greater than zero",
        "description": "Description must be between 1 and 2000"
      }
    }
    ```

### Edit an Item by item id

- Method: PUT
- Authorization required
- Route: /api/items/:itemId
- Request body:
  ```json
  {
    "name": "Pet Item",
    "price": 10.25,
    "description": "The finest pet item available"
  }
  ```
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
      "id": 1,
      "sellerId": 1,
      "name": "Pet Item",
      "shopName": "MikesPetItems",
      "price": 10.25,
      "avgShopRating": 4.75,
      "shopSales": 800,
      "description": "The finest pet item available",
      "shopReviews": 500,
      "itemReviews": 150,
      "imageURLs": [
        "https://www.imageurl.com/image.jpeg1",
        "https://www.imageurl.com/image.jpeg2",
        "https://www.imageurl.com/image.jpeg3",
        "https://www.imageurl.com/image.jpeg4"
      ]
    }
    ```

- Error Response:

  - Status code: 400
  - Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "name": "Name must be be between 1 and 75 characters",
        "price": "Price must be greater than zero",
        "description": "Description must be between 1 and 2000"
      }
    }
    ```

  - Status code: 404
  - Body:

    ```json
    {
      "message": "Item could not be found"
    }
    ```

### Delete an Item by item id

- Authorization required
- Method: DELETE
- Route: /api/items/:itemId
- Request body: none
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error Response:

  - Status code: 404
  - Body:

    ```json
    {
      "message": "Item could not be found"
    }
    ```

### Add an image to an Item by item id

- Authorization required
- Method: POST
- Route: /api/items/:itemId/images
- Request body:

  ```json
  {
    "url": "https://www.imageurl.com/image.jpeg",
    "previewImage": true
  }
  ```

- Successful Response:

  - Status code: 201
  - Body:

    ```json
    {
      "id": 1,
      "url": "https://www.imageurl.com/image.jpeg",
      "previewImage": true
    }
    ```

- Error Response:

  - Status code: 404
  - Body:

    ```json
    {
      "message": "Item could not be found"
    }
    ```

# Reviews

### Get all reviews by item Id

- Method: GET
- Route: /api/items/:itemId/reviews
- Request body: none
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
      "itemReviews": [
        {
          "id": 1,
          "user": { "id": 1, "username": "Mike" },
          "sellerId": 1,
          "itemId": 1,
          "text": "Was indeed the finest pet item available",
          "date": "2022/11/09",
          "starRating": 3,
          "imgUrls": [
               "https://www.imageurl.com/image.jpeg1",
               "https://www.imageurl.com/image.jpeg2",
               "https://www.imageurl.com/image.jpeg3",
               "https://www.imageurl.com/image.jpeg4"
           ]
        }
      ]
    }
    ```

- Error Response:

  - Status code: 404
  - Body:

    ```json
    {
      "message": "Item could not be found"
    }
    ```

### Get review by review id
- Method: GET
- Route: /api/reviews/:reviewId/
- Request body: none
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
       "date": "Wed, 16 Nov 2022 10:11:14 GMT",
       "product_name": "Personalized Dog Bed",
       "product_id": 1,
       "product_price": 53.99,
       "product_url": "https://www.imageurl.com/image.jpeg1",
       "rating": 5,
       "text": "review text",
       "url": "https://www.imageurl.com/image.jpeg2",
       "username": "Johnny's cash exchange"
    }
    ```

- Error Response:

  - Status code: 404
  - Body:

    ```json
    {
      "message": "Review not found"
    }
    ```

### Get session users reviews

- Authentication required
- Method: GET
- Route: /api/session/reviews
- Request body: none
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    [
        {
          "id": 1,
          "item": {
            "itemId": 1,
            "name": "Pet Item",
            "previewImageURL": "http://www.imageurl.com/image.jpeg",
            "shopName": "MikesPetItems"
          },
          "text": "Was indeed the finest pet item available",
          "starRating": 3,
          "date": "2022/11/09"
        }
     ]
    ```

### Get all reviews by seller Id

- Method: GET
- Route: /api/sellers/:sellerId/reviews
- Request body: None
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    [
        {
          "id": 1,
          "user": { "first": "Mick", "last": "Wazzowski" },
          "sellerId": 1,
          "itemId": 1,
          "text": "Was indeed the finest pet item available",
          "date": "2022/11/09",
          "starRating": 3
        }
    ]
    ```

- Error Response:

  - Status code: 404
  - Body:

    ```json
    {
      "message": "seller not found"
    }
    ```

### Post a review by item Id

- Authentication required
- Method: POST
- Route: /api/items/:itemId/reviews
- Request body:

  ```json
  {
    "rating": 5,
    "text": "some review text"
  }
  ```

- Successful Response:

  - Status code: 201
  - Body:

    ```json
    {
      "id": 1,
      "user": { "first": "Mick", "last": "Wazzowski" },
      "sellerId": 1,
      "itemId": 1,
      "text": "Was indeed the finest pet item available",
      "date": "2022/11/09",
      "starRating": 3
    }
    ```

- Error Response:

  - Status code: 400
  - Body:

    ```json
    {
        "message": "validation error"
        "errors": {
            "rating": "must be an integer from 1 to 5",
            "text": "must be between 1 and 255 characters",
        }
    }
    ```

  - Status code: 404
  - Body:

    ```json
    {
      "message": "item not found"
    }
    ```

### Edit a review by review Id

- Authorization requried
- Method: PUT
- Route: /api/reviews/:reviewId
- Request body:
  ```json
  {
    "rating": 5,
    "text": "some review text"
  }
  ```
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
      "id": 1,
      "user": { "first": "Mick", "last": "Wazzowski" },
      "sellerId": 2,
      "itemId": 1,
      "text": "Was indeed the finest pet item available",
      "date": "2022/11/09",
      "starRating": 3
    }
    ```

- Error Response:

  - Status code: 400
  - Body:

    ```json
    {
        "message": "validation error"
        "errors": {
            "rating": "must be an integer from 1 to 5",
            "text": "must be between 1 and 255 characters",
        }
    }
    ```

  - Status code: 404
  - Body:

    ```json
    {
      "message": "review not found"
    }
    ```

### Delete a review by review Id

- Authorization required
- Method: DELETE
- Route: /api/reviews/:reviewId
- Request body: None
- Successful Response:

  - Status code:
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error Response:

  - Status code: 404
  - Body:

    ```json
    {
      "message": "Review not found"
    }
    ```


### Get review images by seller Id

- Authorization required
- Method: GET
- Route: /api/sellers/:sellerId/images
- Request body: None
- Status code: 200
  - Body:

    ```json
    {
      "sellerReviewImages": [
        {
          "id": 1,
          "reviewId": 1,
          "url": "https://reviewimage.jpg"
        }
      ]
    }
    ```

- Error Response:

  - Status code: 404
  - Body:

    ```json
    {
      "message": "seller not found"
    }
    ```



### Add a review image by review Id

- Authorization required
- Method: POST
- Route: /api/reviews/:reviewId/images
- Request body:

  ```json
  {
    "url": "someimage.com"
  }
  ```

- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
      "message": "image successfully created"
    }
    ```

- Error Response:

  - Status code: 404
  - Body:

    ```json
    {
      "message": "review not found"
    }
    ```

  - Status code: 400
  - Body:

    ```json
    {
      "message": "validation error",
      "errors": {
        "url": "url must be url -- lino"
      }
    }
    ```

### Delete a review image by review image id

- Authorization required
- Method: DELETE
- Route: /api/reviewImages/:reviewImageId
- Request body: None
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
      "message": "image successfully deleted"
    }
    ```

- Error Response:

  - Status code: 404
  - Body:

    ```json
    {
      "message": "review image not found"
    }
    ```

# Orders

### Get all session users' orders

- Authentication required
- Method: GET
- Route: /api/session/orders
- Request body: None
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
        "orders": [
        {
            "id": 1
            "totalPrice": 10.75,
            "orderDate": "2022/11/09",
            "items": [
             {
                "id": 1,
                "previewImageURL": "https://www.imageurl.com/image.jpeg",
                "name": "Pet Item",
                "purchasePrice": 10.75,
                "shopName": "MikesPetItems"
                }
            ]
        }
        ]
    }
    ```

### Checkout order

- Authentication requirec
- Method: POST
- Route: /api/orders
- Request body:
  ```json
  {
    "checkoutItems": [
      {
        "id": 1,
        "quantity": 1
      }
    ]
  }
  ```
- Successful Response:

  - Status code: 200
  - Body:

    ```json
    {
      "orderId": 1
    }
    ```
