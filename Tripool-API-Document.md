# Tripool API Document

The Tripool API allows you to perform a calculation for estimated distance, duration and price of Tripool service. To make a calculation for Tripool service from our fareEstimator API, you need to provide the origin and destination with required number of customers. Note that the origin and the destination are both in form of [Gogole Place ID](google-place-id). Here is how the API will work for you.

## HTTP Request Requirements

- Endpoint - `https://api.tripool.app`
- Headers
  - `Content-Type: application/json`
  - `Authorization: Basic [SECRET]`

## `GET /v1/fare_esitmator`

### Request

| Parameter        | Description                        |
| ---------------- | ---------------------------------- |
| origin           | [Google place ID][google-place-id] |
| destination      | [Google place ID][google-place-id] |
| number_of_people | number of passengers               |

### Response

| Name            | Type    | Description          |
| --------------- | ------- | -------------------- |
| meters          | Integer | distance in meters   |
| seconds         | Integer | duration in seconds  |
| price           | Integer | pirce in USD cents   |
| numberOfCarryOn | Integer | number of carry-on   |
| numberOfLuggage | Integer | number of luggage    |
| link            | String  | link to tripool page |

### Example

```
curl -H "Authorization: Basic $AUTH" \
  "https://api.tripool.app/v1/fare_esitmator?origin=$ORIGIN&destination=$DEST&number_of_people=2"
```

```json
{
  "meters": 123,
  "seconds": 456,
  "price":789,
  "numberOfCarryOn": 1,
  "numberOfLuggage": 2,
  "link": "LINK",
}
```

# References

- [Google Place ID][google-place-id]

[google-place-id]: https://developers.google.com/places/place-id
[graph-ql]: https://graphql.org/
