# Carts
`Carts` provide `Users` with personalized ways to group items and purchase them at once. A user can have many carts but each cart belongs to one user.

## Get all your carts
**Endpoint:** `GET /cart`

**Request:**
```bash
curl --request GET \
  --url https://agile-fjord-76138.herokuapp.com/cart/ \
  --header 'authorization: Bearer <INSERT_JWT>'
```
**Response:**
```json
[
  {
    "id": 1,
    "fulfilled": false,
    "user_id": 1,
    "created_at": "2019-01-10T02:35:11.992Z",
    "updated_at": "2019-01-10T02:35:11.992Z"
  },
  {
    "id": 2,
    "fulfilled": false,
    "user_id": 1,
    "created_at": "2019-01-10T02:38:56.468Z",
    "updated_at": "2019-01-10T02:38:56.468Z"
  }
]
```

This returns all the **unfulfilled** carts owned by the currently authenticated user (the API doesn't return fulfilled requests since the payment has already been made, etc. etc.)

## Get specific cart and total
**Endpoint:** `GET /cart/:id`

**Request:**
```bash
curl --request GET \
  --url https://agile-fjord-76138.herokuapp.com/cart/1 \
  --header 'authorization: Bearer <INSERT_JWT>'
```
**Response:**
```json
{
  "products": [
    {
      "id": 3,
      "title": "Shoes",
      "price": "200.0",
      "inventory_count": 12,
      "created_at": "2019-01-10T02:16:44.512Z",
      "updated_at": "2019-01-10T02:16:44.512Z"
    },
    {
      "id": 1,
      "title": "Cookies",
      "price": "2.99",
      "inventory_count": 30,
      "created_at": "2019-01-10T02:12:25.141Z",
      "updated_at": "2019-01-10T02:26:51.332Z"
    }
  ],
  "total": "202.99"
}
```
Returns the list of products in your shopping cart with `id` of `:id` and the calculated total (assumes you're only buying one of each product. If you're buying more, you need to add the same product multiple times).

## Checking out (purchase) cart
**Endpoint:** `GET /cart/:id/purchase`

**Request:**
```bash
curl --request GET \
  --url https://agile-fjord-76138.herokuapp.com/cart/1/purchase \
  --header 'authorization: Bearer <INSERT_TOKEN>'
```
**Response:**
```json
{
  "id": 1,
  "fulfilled": true,
  "user_id": 1,
  "created_at": "2019-01-10T02:35:11.992Z",
  "updated_at": "2019-01-10T02:53:25.264Z"
}
```
Purchases all the items in the cart specified with `:id` (as long as that cart belongs to you). If an item is not available (inventory_count of 0 or less) then it'll return an error and not purchase any of the items.

## Create a cart
**Endpoint:** `POST /cart`

**Request:**
```bash
curl --request POST \
  --url https://agile-fjord-76138.herokuapp.com/cart/ \
  --header 'authorization: Bearer <INSERT_JWT>'
```
**Response:**
```json
{
  "id": 1,
  "fulfilled": false,
  "user_id": 1,
  "created_at": "2019-01-10T02:35:11.992Z",
  "updated_at": "2019-01-10T02:35:11.992Z"
}
```

This creates a new, empty and unfulfilled cart that belongs to the currently authenticated user.

## Adding products to a cart
**Endpoint:** `PUT /cart/:id/add/:product_id`

**Request:**
```bash
curl --request PUT \
  --url https://agile-fjord-76138.herokuapp.com/cart/1/add/1 \
  --header 'authorization: Bearer <INSERT_JWT>'
```
**Response:**
```json
{
  "id": 1,
  "title": "Cookies",
  "price": "2.99",
  "inventory_count": 30,
  "created_at": "2019-01-10T02:12:25.141Z",
  "updated_at": "2019-01-10T02:26:51.332Z"
}
```
Adds an existing product with specified `:product_id` (regardless of inventory_count) to the user's cart which is specified by `:id`

## Removing products from a cart
**Endpoint:** `PUT /cart/:id/remove/:product_id`

**Request:**
```bash
curl --request PUT \
  --url https://agile-fjord-76138.herokuapp.com/cart/1/remove/3 \
  --header 'authorization: Bearer <INSERT_JWT>'
```
**Response:**
```json
{
  "message": "Success"
}
```
Removes an existing product with specified `:product_id` (regardless of inventory_count) from the user's cart which is specified by `:id`