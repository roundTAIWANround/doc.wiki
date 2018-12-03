# Tripool API Document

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

### Places ([[Place!](#Place)])

| Argument | Type      | Description                                 |
| -------- | --------- | ------------------------------------------- |
| ids      | [String!] | Array of [Google place ID][google-place-id] |

#### Example

request:

```graphql
query {
  places(ids: ["ChIJCZEzfnKpQjQRy75KOs4xSsM", "ChIJ18Dqz3EFbjQRc2MldwIX_ik"]) {
    id
    name
    address
    type
    provider
    placeId
    pickUpDropOffLocations {
      name
      note
    }
  }
}
```

curl:

```
curl 'https://api.tripool.app/graphql' \
  -H 'Authorization: Basic bW96aW86dHJpcG9vb29s' \
  -H 'Content-Type: application/json' \
  --data '{"query":"query{places(ids:[\"ChIJCZEzfnKpQjQRy75KOs4xSsM\", \"ChIJ18Dqz3EFbjQRc2MldwIX_ik\"]){id name address type provider placeId pickUpDropOffLocations{name note}}","variables":{}}'
```

response:

```json
{
  "data": {
    "places": [
      {
        "id": "taipei-main-station",
        "name": "Taipei Main Station",
        "address": "Taipei station, No. 3, Beiping West Road, Zhongzheng District, Taipei City, Taiwan 100",
        "type": "station",
        "provider": "internal",
        "placeId": "ChIJCZEzfnKpQjQRy75KOs4xSsM",
        "pickUpDropOffLocations": [
          {
            "name": "West Exit 3",
            "note": "Taipei Main Station"
          }
        ]
      },
      {
        "id": "kaohsiung-hsr-station",
        "name": "Kaohsiung HSR Station",
        "address": "No. 570, Chongsin Rd, Zuoying District, Kaohsiung City, Taiwan 813",
        "type": "station",
        "provider": "internal",
        "placeId": "ChIJ18Dqz3EFbjQRc2MldwIX_ik",
        "pickUpDropOffLocations": [
          {
            "name": "Kaohsiung HSR Station Exit 4",
            "note": ""
          }
        ]
      }
    ]
  }
}
```

### Hex (String)

| Argument | Type    | Description                                                                                                                                                             |
| -------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| input    | String! | translate `from`([Place](#Place)), `to`([Place](#Place)) and ．`people` data to string for querying url. Note that `id` of [Place](#Place) type should not be included. |

#### Example

If given data as follows

```json
{
  "from": {
    "address": "Fengjia Rd., Xitun Dist., Taichung City 407, Taiwan (R.O.C.)",
    "image": "https://staging-tripool-app.s3.amazonaws.com/assets/places/fengjia-night-market.jpg",
    "name": "Fengjia Night Market",
    "pickUpDropOffLocations": [],
    "placeId": "ChIJb1L9ziMWaTQRr1giiCI3pXk",
    "provider": "internal",
    "type": "spot"
  },
  "people": "2",
  "to": {
    "address": "Chengdu Rd., Wanhua Dist., Taipei City 108, Taiwan (R.O.C.)",
    "image": "https://staging-tripool-app.s3.amazonaws.com/assets/places/ximending.jpg",
    "name": "Ximending",
    "pickUpDropOffLocations": [
      {
        "name": "Westgate Hotel",
        "note": ""
      }
    ],
    "placeId": "ChIJq4TFPwmpQjQRqhJecqbaRTE",
    "provider": "internal",
    "type": "spot"
  }
}
```

Then, transfer this data into string and assign it as input.

request:

```graphql
query {
  hex(
    input: "{\"from\":{\"address\":\"Fengjia Rd., Xitun Dist., Taichung City 407, Taiwan (R.O.C.)\",\"image\":\"https://staging-tripool-app.s3.amazonaws.com/assets/places/fengjia-night-market.jpg\",\"name\":\"Fengjia Night Market\",\"pickUpDropOffLocations\":[],\"placeId\":\"ChIJb1L9ziMWaTQRr1giiCI3pXk\",\"provider\":\"internal\",\"type\":\"spot\"},\"people\":\"2\",\"to\":{\"address\":\"Chengdu Rd., Wanhua Dist., Taipei City 108, Taiwan (R.O.C.)\",\"image\":\"https://staging-tripool-app.s3.amazonaws.com/assets/places/ximending.jpg\",\"name\":\"Ximending\",\"pickUpDropOffLocations\":[{\"name\":\"Westgate Hotel\",\"note\":\"\"}],\"placeId\":\"ChIJq4TFPwmpQjQRqhJecqbaRTE\",\"provider\":\"internal\",\"type\":\"spot\"}}"
  )
}
```

curl:

```
curl 'https://api.tripool.app/graphql' \
  -H 'Authorization: Basic bW96aW86dHJpcG9vb29s' \
  -H 'Content-Type: application/json' \
  --data '{"query":"query{hex(iput:"{\"from\":{\"address\":\"Fengjia Rd., Xitun Dist., Taichung City 407, Taiwan (R.O.C.)\",\"image\":\"https://staging-tripool-app.s3.amazonaws.com/assets/places/fengjia-night-market.jpg\",\"name\":\"Fengjia Night Market\",\"pickUpDropOffLocations\":[],\"placeId\":\"ChIJb1L9ziMWaTQRr1giiCI3pXk\",\"provider\":\"internal\",\"type\":\"spot\"},\"people\":\"2\",\"to\":{\"address\":\"Chengdu Rd., Wanhua Dist., Taipei City 108, Taiwan (R.O.C.)\",\"image\":\"https://staging-tripool-app.s3.amazonaws.com/assets/places/ximending.jpg\",\"name\":\"Ximending\",\"pickUpDropOffLocations\":[{\"name\":\"Westgate Hotel\",\"note\":\"\"}],\"placeId\":\"ChIJq4TFPwmpQjQRqhJecqbaRTE\",\"provider\":\"internal\",\"type\":\"spot\"}}")}","variables":{}}'
```

response:

```json
{
  "data": {
    "hex": "d8f9415fdf2ba9c4"
  }
}
```

#### How to generate url

Contact the `name` of from [Place](#Place) and to [Place](#Place) followed by the hex string you obtain with slashes for the targetting link to Tripool website:

##### Example

```
https://www.tripool.app/zh-TW/Fengjia%20Night%20Market/Ximending/d8f9415fdf2ba9c4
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

### Place

| Field                  | Type                    | Description                                             |
| ---------------------- | ----------------------- | ------------------------------------------------------- |
| id                     | String!                 | Only for tripool internal                               |
| placeId                | String!                 | Google place ID                                         |
| name                   | String!                 |                                                         |
| address                | String!                 |                                                         |
| type                   | String!                 |                                                         |
| provider               | String!                 |                                                         |
| image                  | String!                 |                                                         |
| pickUpDropOffLocations | [PickUpDropOffLocation] | 只有 `type` 是 `station`、`airport` 和 `place` 時才有用 |

# References

- [Google Place ID][google-place-id]
- [GraphQL][graph-ql]

[google-place-id]: https://developers.google.com/places/place-id
[graph-ql]: https://graphql.org/
