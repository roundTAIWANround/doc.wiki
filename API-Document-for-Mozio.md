# Tripool API Document for Mozio

The Tripool API is organized as [GraphQL][graph-ql]. This API allows you to perform a calculation for estimated distance, duration and price of Tripool service. To make a calculation for Tripool service from our fareEstimator API, you need to provide the origin and destination with required number of customers. Note that the origin and the destination are both in form of [Gogole Place ID](google-place-id). Here is how the API will work for you.

## HTTP Request Requirements

- API Endpoint - `https://api.tripool.app/graphql`
- Request Method - `POST`
- Headers
  - `Content-Type: application/json`
  - `Authorization: Basic bW96aW86dHJpcG9vb29s`

## Queries

### fareEstimator ([`FareEstimator!`](#FareEstimator))

| Argument       | Type    | Description                        |
| -------------- | ------- | ---------------------------------- |
| origin         | String! | [Google place ID][google-place-id] |
| destination    | String! | [Google place ID][google-place-id] |
| numberOfPeople | Int!    | number of passengers               |

#### Example

request:

```graphql
query {
  fareEstimator(
    origin: "ChIJCZEzfnKpQjQRy75KOs4xSsM"
    destination: "ChIJ18Dqz3EFbjQRc2MldwIX_ik"
    numberOfPeople: 2
  ) {
    meters
    seconds
    price
    numberOfCarryOn
    numberOfLuggage
  }
}
```

curl:

```
curl 'https://api.tripool.app/graphql' \
  -H 'Authorization: Basic bW96aW86dHJpcG9vb29s' \
  -H 'Content-Type: application/json' \
  --data '{"query":"query{fareEstimator(origin:\"ChIJCZEzfnKpQjQRy75KOs4xSsM\" destination:\"ChIJ18Dqz3EFbjQRc2MldwIX_ik\" numberOfPeople:2){meters seconds price numberOfCarryOn numberOfLuggage}}","variables":{}}'
```

response:

```json
{
  "data": {
    "fareEstimator": {
      "meters": 344069,
      "seconds": 13321,
      "price": 15770,
      "numberOfCarryOn": 2,
      "numberOfLuggage": 2
    }
  }
}
```

## Types

### FareEstimator

| Field           | Type   | Description                                             |
| --------------- | ------ | ------------------------------------------------------- |
| price           | Float! | US dollar in cents, ex. the value `100.0` equals `US$1` |
| meters          | Int!   | cost of distance in meters                              |
| seconds         | Int!   | cost of time in seconds                                 |
| numberOfCarryOn | Int!   | maximum number of carry-on luggages                     |
| numberOfLuggage | Int!   | maximum number of check-in luggages                     |

# References

- [Google Place ID][google-place-id]
- [GraphQL][graph-ql]

[google-place-id]: https://developers.google.com/places/place-id
[graph-ql]: https://graphql.org/
