# Users
Before using the API you need to register and login as a user. This provides access to your personalized set of `Carts` to which you can add `Products` to and fulfill an order.

## Register
**Endpoint:** `POST /users/create`

**Request:**
```bash
curl --request POST \
  --url https://agile-fjord-76138.herokuapp.com/users/create \
  --header 'content-type: application/json' \
  --data '{
	"user": {
		"email": "<INSERT_EMAIL>",
		"password": "<INSERT_PASSWORD>"
	}
}'
```
**Response:**
```json
{
  "message": "User was created"
}
```
> Note: Please use a dummy password! The API only keeps a salted hash of the password (not the password itself) but it's best use a dummy pass to stay safe from man-in-the-middle attacks.

The API should return a `201` status code along with a message indicating a successful user creation.

## Login
**Endpoint:** `POST /user_token`

**Request:**
```bash
curl --request POST \
  --url https://agile-fjord-76138.herokuapp.com/user_token \
  --header 'content-type: application/json' \
  --data '{
	"auth": {
		"email": "<INSERT_EMAIL>",
		"password": "<INSERT_PASSWORD>"
	}
}'
```
**Response:**
```json
{
  "jwt": "<JSON_WEB_TOKEN>"
}
```

Once you log in, you'll receive a JWT that is valid for **1 hour** (after that it becomes invalid and you need to log in again). You will use this JWT in subsequent API requests with the `Cart` and `Product` APIs.
