### ** [Scissors API Documentation](https://github.com/Ojima-Grace/scissors)**

### Welcome to the Scissors API documentation! This API allows users to shorten long URLs, manage their shortened links, view click counts and analytics, and generate QR codes for the shortened URLs. Before using the API, users need to authenticate and obtain an access token.

**# Authentication**

To access the API, users need to go through the authentication process. Here's how you can get started:

**Signup**
**Endpoint: POST /auth/signup**

Allows a user to create an account.

**Notes:**

Request Body should include "username", "email" and "password" fields.
Successful signup will return a message confirming the signup.

**Login**
**Endpoint: POST /auth/login**

Allows a user to log in and obtain an access token.

**Notes:**

Request Body should include "email" and "password" fields.
Successful login will return an access token.

**Access Token**

For all subsequent API requests, the user needs to include the access token in the **Authorization** header:
Authorization: Bearer your_access_token

**# Shorten URL**

With a valid access token, users can shorten long URLs using the following endpoint:

**Endpoint: POST /shorturl/shorturl**

**Notes:**

Requires a valid access token in the Authorization header.
Request Body should include the "long_url" and (optional) "short_url" fields.
Successful response will return the customized shortened URL if a short_url is provided or a generated random string if the short_url is not provided in the "short_url" field.

**# Redirect **

Users can redirect their shortened url to the long_url website:

**Endpoint: GET /shorturl/{short_url}**

**Notes:**

Replace {short_url} with the short URL identifier.
Successful response will redirect to the long_url website.

**# Link History**

Users can view their link history and retrieve information about their shortened links:

**Endpoint: GET /shorturl/link_history**

**Notes:**

Requires a valid access token in the Authorization header.
Successful response will include an array of shortened links with their corresponding long URLs and creation timestamps.

**# Click Counts**

Users can get click counts for their shortened links:

**Endpoint: GET /clicks/{short_url}**

**Notes:**

Requires a valid access token in the Authorization header.
Replace {short_url} with the short URL identifier.
Successful response will include click counts.

**# Delete** 

Users can delete their shortened links:

**Endpoint: DELETE /shorturl/delete/{short_url}**

**Notes:**

Requires a valid access token in the Authorization header.
Replace {short_url} with the short URL identifier.
Successful response will a message stating that the Shortened url has been deleted.

**# Analytics**

Users can get analytics for their shortened links:

**Endpoint: GET /analytics/analytics/{short_url}**

**Notes:**

Requires a valid access token in the Authorization header.
Replace {short_url} with the short URL identifier.
Successful response will include click timestamp, IP address and user agent.

**# Generate QR Code**

Users can generate a QR code for a shortened URL:

**Endpoint: GET /qrcode/generate**

**Notes:**

Request Body should include "short_url" field for an already shortened url.
Requires a valid access token in the Authorization header.
Successful response will provide the QR code image file.

**# Download QR Code**

Users can download the QR code for a shortened URL:

**Endpoint: GET /qrcode/{short_url}**

**Notes:**

Requires a valid access token in the Authorization header.
Replace {short_url} with the short URL identifier.
Initiates the download of the QR code image file.

That's it! You can now use the API to authenticate, create shortened URLs, manage your link history, get click counts and analytics, and generate and download QR codes for your shortened URLs. Happy shortening!