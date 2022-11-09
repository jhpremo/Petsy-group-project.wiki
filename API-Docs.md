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
### Get one items details by item id
* Method: GET
* Route: /api/items/:itemId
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

### Post an item
* Method: POST
* Route: /api/items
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

### Edit an Item by item id
* Method: PUT
* Route: /api/items/:itemId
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

### Delete an Item by item id
* Method: DELETE
* Route: /api/item/:itemId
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

### Add an image to an Item by item id
* Method: POST
* Route: /api/items/:itemId/images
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

# Reviews

### Get all reviews by item Id
* Method: GET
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

### Get session users reviews
* Method: GET
* Route: /api/session/reviews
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
* Response body:

### Delete a review by review Id
* Method: DELETE
* Route: /api/reviews/:reviewId
* Request body:
* Response body:

### Add a review image by review Id
* Method: POST
* Route: /api/reviews/:reviewId/images
* Request body:
* Response body:

### Delete a review image by review image id
* Method: DELETE
* Route: /api/reviewImages/:reviewImageId
* Request body:
* Response body:

# Orders

### Get all session users orders
* Method: GET
* Route: /api/session/orders
* Request body:
* Response body:

### Checkout order
* Method: POST
* Route: /api/orders
* Request body:
* Response body:

