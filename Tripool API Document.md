# Tripool API Document

The Tripool API allows you to perform a calculation for estimated distance, duration and price of Tripool service. To make a calculation for Tripool service from our fareEstimator API, you need to provide the origin and destination with required number of customers. Note that the origin and the destination are both in form of [Gogole Place ID][google-place-id]. Here is how the API will work for you.

## HTTP Request Requirements

- Endpoint - `https://api.tripool.app`
- Headers
  - `Authorization` - `Basic [SECRET]`
  - `Accept-Language` - supported langauges: zh-TW, en, ja, zh-CN, ko, th, vi, id, ru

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
AUTH='[SECRET]'
ORIGIN='ChIJP87uChmRbjQREFRVa9-5dYE'
DEST='ChIJk0fFLBiabjQR8TyhhaHdCbg'

curl \
  -H "Authorization: Basic $AUTH" \
  -H 'Accept-Language: zh-TW' \
  "https://api.tripool.app/v1/fare_esitmator?\
origin=$ORIGIN&destination=$DEST&number_of_people=2"
```

```json
{
  "meters": 10304,
  "seconds": 989,
  "price": 1521,
  "number_of_carryon": 2,
  "number_of_luggage": 2,
  "link": "https://www.tripool.app/zh-TW/search/%E6%B0%B4%E4%B8%8A%E9%84%89%E5%85%AC%E6%89%80/%E5%98%89%E7%BE%A9%E7%AB%99/80d21b74745226fe"
}
```

# References

- [Google Place ID][google-place-id]

[google-place-id]: https://developers.google.com/places/place-id
