# Sample Stripe API doc

## Introduction
* What is the Stripe API, and what is it all about. Is is Rest?
* What can you use the API for
## How to Connect the stripe API
* To connect to the Stripe API, you need to use the base URL: https://api.stripe.com
* You need to register for an account on stripe.com to be able to get full access
## How to Authenticate Stripe API
* go there, obtain auth key
* What type of auth does Stipe support....bearer token, etc
* give an example of how it may go, like:  -u sk_test_51PCLekBeBhVL8Zl7JGxXB6Cj4YsT9f2LXHoMC3K1ITuLnogRgzNbkO0t5ewVEwkMO8c3qw454mXzbp2Ppx4PvlnH00Hvfva1Dv:
*
## Requests and Responses
* What requests can you use
* What will be ur response  

## Functionality
* What can developers do with the Stripe API:
* * Check balance
* * Resolve disputes
### Balance
This request can be used to find out the balance of a credit card
GET Operation is performed 
* **Endpoint:** `{{baseUrl}}/v1/balance`

#### Responses
**Response:** Returns standard code

Response code: `200: OK`


`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

#### Parameters

`Parameter1` - this is when you shoul duse it; type (string? or JSON), Optional or Mandatory, do we have prefixed values?







