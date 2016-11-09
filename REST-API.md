Mentor exposes several REST endpoints. All endpoints are nested under

   `<base-mentor-url>/api/`

All services return responses in JSON format.

Mandatory parameters are printed in **bold**.

For testing purposes, we recommend command line utility [curl](http://curl.haxx.se/) or Chrome extension [Postman](https://chrome.google.com/webstore/detail/fhbjgbiflinjbdggehcddcbncdddomop).

## Application status

**URL:** http://localhost:1800/api/status

**HTTP method:** GET

**Parameters:** None

**Response:** Application status.

**Examples:**

* http://localhost:1800/api/status

## Users list

**URL:** http://localhost:1800/api/user/list

**HTTP method:** GET

**Parameters:**

| Parameter | Description |
| ------- | ----------- |
| **`name`** | Show only users with given name (may be only part of name) |
| **`email`** | Show only user (only one!) with given e-mail |
| **`count`** | How many users to return (if omitted, all users are returned) |
| **`offset`** | Ordinal at which to start counting (if ommited first `count` of users are returned) |

**Response:** List of users.

**Examples:**

* http://localhost:1800/api/user/list

* http://localhost:1800/api/user/list?name=tesla

## User details

