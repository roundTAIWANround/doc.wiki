# Tripool API Document

The Tripool API allows you to perform a calculation for estimated distance, duration and price of Tripool service. To make a calculation for Tripool service from our fareEstimator API, you need to provide the origin and destination with required number of customers. Note that the origin and the destination are both in form of [Gogole Place ID](google-place-id). Here is how the API will work for you.

## HTTP Request Requirements

- API Endpoint - `https://api.tripool.app/api/v1/fareEsitmator`
- Request Method - `POST`
- Headers
  - `Content-Type: application/json`
  - `Authorization: Basic bW96aW86dHJpcG9vb29s`

## Input

| Argument       | Type    | Description                        |
| -------------- | ------- | ---------------------------------- |
| origin         | String! | [Google place ID][google-place-id] |
| destination    | String! | [Google place ID][google-place-id] |
| numberOfPeople | Int!    | number of passengers               |

## Output

| Name       | Type    | Description                        |
| -------------- | ------- | ---------------------------------- |
| meters         | Int! | Distance in meters |
| seconds    | Int! | Duration in seconds |
| price          | Int!    | Pirce in USD cents |
| numberOfCarryOn | Int! | number of carry-on |
| numberOfLuggage | Int! | number of luggage |
| url  | String! | Url to tripool page | 


#### Example

request:

curl:

```
curl 'https://api.tripool.app/api/v1/fareEstimator' \
  -H 'Authorization: Basic bW96aW86dHJpcG9vb29s' \
  -H 'Content-Type: application/json' \
  --data ''
```

response:

```json

```





# References

- [Google Place ID][google-place-id]

[google-place-id]: https://developers.google.com/places/place-id
[graph-ql]: https://graphql.org/
