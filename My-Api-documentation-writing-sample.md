This is the technical writing portfolio of Leonard Osawe



# Sample Stripe API Documentation
## Introduction
  What is stripe; What's this API all about; Use this API for ... finance Management of online store...
## How to connect to the stripe API
... To connect to the stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access...

##How to Authenticate to stripe API
go there... do that ... obtain the API key.
Stripe API supports the following types of authentication:
- bearer token ....
give an example how it may look like: "Authorization: Bearer sk_test_51SKIX01beb0g1QFfwKJpT7wSOgUsvSa2UFdqI6JDwlQhgm3nzjMVCYCxHFuD5bcURJ17JlESrpD0jGJtuXaorZH100rGPawgje"

## Request and Responses of the Stripe API

What are the requests you can use....
What can you expect as a response..
200 okay...
400 Bad Request...


## Functionality 
What can one do using the Stripe API?

As a developer using the stripe API you can:
- Check the balance on a credit card
- ...
### Balance
You can use the balance request to find out what's the amount available on a credit card...


GET operation is possible only for this request!
End-point for this operation: 

`{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard codes.

Response Code `200: OK`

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
    `],`
    `"refund_and_dispute_prefunding": {`
        `"available": [`
            `{`
                `"amount": 0,`
                `"currency": "usd"`
            `}`
        `],`
        `"pending": [`
            `{`
                `"amount": 0,`
                `"currency": "usd"`
            `}`
        `]`
    `}`
`}`




#### Parameters:

`parameter1` - this is when you should use it; optional/mandatory; do we have prefixed values; enter an example...


