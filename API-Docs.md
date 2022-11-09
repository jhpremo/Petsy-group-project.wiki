# Session


# Items

### Get items
* Method: GET
* Route: /api/items
* Query parameters:
  * page
  * size
  * minPrice
  * maxPrice
  * keywords
  * sellerId
* Request body: none
* Successful Response:
  * Status code: 200
  * Body:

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
                },
            ]
        }

    ```
### Get one items details by item id
* Method: GET
* Route: /api/items/:itemId
* Request body:
* Successful Response:
  * Status code: 200
  * Body:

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
* Error Response:
  * Status code: 404
  * Body:

    ```json
    {
        "message": "Item could not be found"
    }
    ```

### Post an item
* Method: POST
* Route: /api/items
* Request body:
    ```json
    {
        "name": "Pet Item",
        "price": 10.25,
        "description": "The finest pet item available"
    }
    ```
* Successful Response:
  * Status code: 201
  * Body:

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
* Error Response:
  * Status code: 400
  * Body:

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
* Method: PUT
* Route: /api/items/:itemId
* Request body:
    ```json
    {
        "name": "Pet Item",
        "price": 10.25,
        "description": "The finest pet item available"
    }
    ```
* Successful Response:
  * Status code: 200
  * Body:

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
* Error Response:
  * Status code: 400
  * Body:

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
  * Status code: 404
  * Body:

    ```json
    {
        "message": "Item could not be found"
    }
    ```


### Delete an Item by item id
* Method: DELETE
* Route: /api/item/:itemId
* Request body: none
* Successful Response:
  * Status code: 200
  * Body:

    ```json
    {
        "message": "Successfully deleted"
    }
    ```
* Error Response:
  * Status code: 404
  * Body:

    ```json
    {
        "message": "Item could not be found"
    }
    ```

### Add an image to an Item by item id
* Method: POST
* Route: /api/items/:itemId/images
* Request body:

    ```json
    {
        "url": "https://www.imageurl.com/image.jpeg",
        "previewImage": true
    }
    ```
* Successful Response:
  * Status code: 201
  * Body:

    ```json
    {
        "id": 1,
        "url": "https://www.imageurl.com/image.jpeg",
        "previewImage": true
    }
    ```
* Error Response:
  * Status code: 404
  * Body:

    ```json
    {
        "message": "Item could not be found"
    }
    ```

# Reviews

### Get all reviews by item Id
* Method: GET
* Route: /api/items/:itemId/reviews
* Request body: none
* Successful Response:
  * Status code: 200
  * Body:

    ```json
    {
        "itemReviews": [
            {
                "id": 1,
                "user": {"id":1, "first": "Mick", "last": "Wazzowski"},
                "sellerId": 1,
                "itemId": 1,
                "text": "Was indeed the finest pet item available",
                "date": "2022/11/09",
                "starRating": 3
            }
        ]
    }
    ```
* Error Response:
  * Status code: 404
  * Body:

    ```json
    {
        "message": "Item could not be found"
    }
    ```

### Get session users reviews
* Method: GET
* Route: /api/session/reviews
* Request body: none
* Successful Response:
  * Status code: 200
  * Body:

    ```json
    {
        "userReviews": [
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
    }
    ```

### Get all reviews by seller Id
* Method: GET
* Route: /api/sellers/:sellerId/reviews
* Request body:
* Response body:

### Post a review by item Id
* Method: POST
* Route: /api/items/:itemId/reviews
* Request body:
* Successful Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```
* Error Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```

### Edit a review by review Id
* Method: PUT
* Route: /api/reviews/:reviewId
* Request body:
* Successful Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```
* Error Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```

### Delete a review by review Id
* Method: DELETE
* Route: /api/reviews/:reviewId
* Request body:
* Successful Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```
* Error Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```

### Add a review image by review Id
* Method: POST
* Route: /api/reviews/:reviewId/images
* Request body:
* Successful Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```
* Error Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```

### Delete a review image by review image id
* Method: DELETE
* Route: /api/reviewImages/:reviewImageId
* Request body:
* Successful Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```
* Error Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```

# Orders

### Get all session users orders
* Method: GET
* Route: /api/session/orders
* Request body:
* Successful Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```
* Error Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```

### Checkout order
* Method: POST
* Route: /api/orders
* Request body:
* Successful Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```
* Error Response:
  * Status code:
  * Body:

    ```json
    {

    }
    ```
