Each API Request must include the following HEADERS:

```
x-api-key: ${API_KEY}
x-timestamp: ${TIMESTAMP}
x-correlation-id: ${CORRELATION_ID}
x-signature: ${SIGNATURE}
```

## `x-api-key`

This is the api key assigned to each merchant.  It is part of a matched pair of `api-key` and `api-secret` that you would get from Omnyway. The `api-secret` is used in creating the HMAC Signature described below.

## `x-timestamp`

The unix EPOCH in seconds. In Javascript:
```
var timestamp = Math.floor(new Date().getTime() / 1000);
```

## `x-correlation-id`

A unique alhpanumeric value for each "Session" Convention is to prefix the Correlation-ID with something useful, related to the usecase. Primarily to differentiate between production data, test data, use case or health check.

For example, this is the template for requests from our Runscope Smoke Tester:
```
RUNSCOPE-{{random_int(111111111,999999999)}}
```

## `x-signature`

This is an HMAC SHA256 signature calculated from many of the elements of the API Request.

