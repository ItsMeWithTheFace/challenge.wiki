`Products` are items that can be placed in many `Carts`. In order to buy a product, it needs to be available (have an `inventory_count` > 0) and it needs to be present in your cart.

## View all products
**Endpoint:** `GET /products`

**Request:**
```bash
curl --request GET \
  --url https://agile-fjord-76138.herokuapp.com/products \
  --header 'authorization: Bearer <INSERT_JWT>'
```
**Response:**
```json
[
  {
    "id": 1,
    "title": "Cookies",
    "price": "0.99",
    "inventory_count": 30,
    "created_at": "2019-01-10T02:12:25.141Z",
    "updated_at": "2019-01-10T02:12:25.141Z"
  },
  {
    "id": 3,
    "title": "Shoes",
    "price": "200.0",
    "inventory_count": 0,
    "created_at": "2019-01-10T02:16:44.512Z",
    "updated_at": "2019-01-10T02:16:44.512Z"
  }
]
```

This returns all the products in the system, regardless if they're available or not.

You can filter out the unavailable ones (the products with `inventory_count` <= 0) by adding the query parameter `available=true` to the URL during this GET request (i.e., `https://agile-fjord-76138.herokuapp.com/products?available=true`).

## View specific product
**Endpoint:** `GET /products/:id`

**Request:**
```bash
curl --request GET \
  --url https://agile-fjord-76138.herokuapp.com/products/1 \
  --header 'authorization: Bearer <INSERT_JWT>'
```
**Response:**
```json
{
  "id": 1,
  "title": "Cookies",
  "price": "0.99",
  "inventory_count": 30,
  "created_at": "2019-01-10T02:12:25.141Z",
  "updated_at": "2019-01-10T02:12:25.141Z"
}
```

This returns a product with the `id` passed into `:id`. It returns the product regardless of whether it is available or not.

## Add a product
**Endpoint:** `POST /products`

**Request:**
```bash
curl --request POST \
  --url https://agile-fjord-76138.herokuapp.com/products \
  --header 'authorization: Bearer <INSERT_JWT>' \
  --header 'content-type: application/json' \
  --data '{
	"title": "Cookies",
	"price": 0.99,
	"inventory_count": 30
}'
```
**Response:**
```json
{
  "id": 1,
  "title": "Cookies",
  "price": "0.99",
  "inventory_count": 30,
  "created_at": "2019-01-10T02:12:25.141Z",
  "updated_at": "2019-01-10T02:12:25.141Z"
}
```

This will create a new product with an inventory count, price and title. An `id` is returned for use in subsequent requests.

## Update a product
**Endpoint:** `PUT /products/:id`

**Request:**
```bash
curl --request PUT \
  --url https://agile-fjord-76138.herokuapp.com/products/1 \
  --header 'authorization: Bearer <INSERT_JWT>' \
  --header 'content-type: application/json' \
  --data '{
	"title": "Cookies",
	"price": 2.99
}'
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

You can update a product with new prices, inventory counts and titles by indicating the new value in the JSON body of the request.