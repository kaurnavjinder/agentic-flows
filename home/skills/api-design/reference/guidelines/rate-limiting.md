# Rate Limiting and Throttling

Throttling through rate limiting is a technique used to control the rate at which 
requests can be made to an API. It is used to ensure that the resource is available to all
users.

> 🔍 **Note:** Rate limiting and throttling are the responsibility of the API gateway. Therefore the actual implementation of an API should not enforce any limits. This is because we want a uniform mechanism across all APIs. Additionally, pricing of API access will be connected to rate limits and quotas, so this must be governed centrally. 


API rate limiting and throttling helps ensure the stability and performance of our systems,
while also helping to protect against malicious attacks such as DoS and DDoS attacks.

Explicit rate limiting helps communicate to our clients how they should consume our APIs by
setting expectations to maximum request volume. This in turn mitigates poor integrations
that typically hammer our systems with unnecessary requests.

## ✅ Apply rate limits to external APIs

All APIs made available for external consumption are to be subject to rate limiting.

Choose threshold values that makes sense for your particular API and its associated
use-cases.

## ✅ Document explicit rate limits

Be upfront and explicit about the rate limit thresholds of your API and document
them properly.

## ✅ Use HTTP 429 and headers when throttling requests

When a client exceeds their allotted request rate, your API is to respond
with [**HTTP status code 429** `Too Many Requests`](https://datatracker.ietf.org/doc/html/rfc6585#section-4).

The response must also contain a `Retry-After` header indicating how long the client must
wait before making a new request.

The `Retry-After` header should contain the number of seconds to delay.