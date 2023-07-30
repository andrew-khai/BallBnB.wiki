```js
store = {
  session: {},
  spots: {
    // Notice there are two slices of state within spots. This is to handle your two different routes for getting a spot.
    // Refer to your API Docs to get more information.
    allSpots: {
      1: {
            "id": 1,
            "ownerId": 1,
            "address": "123 Disney Lane",
            "city": "San Francisco",
            "state": "California",
            "country": "United States of America",
            "lat": 37.7645358,
            "lng": -122.4730327,
            "name": "Matterhorn Basketball Court",
            "description": "Ever wonder what's at the top of the mountain? Well here's the secret it's the Matterhorn Basketball Court!",
            "price": 1234,
            "previewImage": "image url",
            "avgRating": 3.5
        },
        {
            "id": 2,
            "ownerId": 2,
            "address": "0001 Milky Way Lane",
            "city": "Moon City",
            "state": "Space",
            "country": "Galaxy",
            "lat": 38.7645358,
            "lng": -121.4730327,
            "name": "Black Hole",
            "description": "Very quiet basketball court. Only one light at this court...and it's the SUN.",
            "price": 500000,
            "previewImage": "no preview",
            "avgRating": 3
        },
        {
            "id": 3,
            "ownerId": 3,
            "address": "10 Seaside Lane",
            "city": "City of Atlantis",
            "state": "Atlantis",
            "country": "United States of America",
            "lat": -26.6841201,
            "lng": -122.0173401,
            "name": "Atlantis",
            "description": "Come swim with the fishes and play a few games...if you dare.",
            "price": 7500000,
            "previewImage": "image url",
            "avgRating": 1
        }
      },
      // These optional ordered lists are for you to be able to store an order in which you want your data displayed.
      // you can do this on the frontend instead of in your slice is state which is why it is optional.
      optionalOrderedList: [],
    },
    // Notice singleSpot has more data that the allSpots slice. Review your API Docs for more information.
    singleSpot: {
    "id": 1,
    "ownerId": 1,
    "address": "123 Disney Lane",
    "city": "San Francisco",
    "state": "California",
    "country": "United States of America",
    "lat": 37.7645358,
    "lng": -122.4730327,
    "name": "Matterhorn Basketball Court",
    "description": "Ever wonder what's at the top of the mountain? Well here's the secret it's the Matterhorn Basketball Court!",
    "price": 1234,
    "numReviews": 2,
    "avgStarRating": 3.5
    "SpotImages": [
        {
            "id": 1,
            "url": "image url",
            "preview": true
        }
    ],
    "Owner": {
        "id": 1,
        "firstName": "Demo",
        "lastName": "Lition"
    },
}
      },
    },
  },
  // Again the idea here is two have separate slices for the different data responses you receive from your routes.
  // For example, you could use each of these slices specifically for the component you are dealing with on the frontend.
  reviews: {
    // When on a single spot, use the spot slice.
    spot: {
      1: {
            "id": 1,
            "spotId": 1,
            "userId": 2,
            "review": "Good place!",
            "stars": 5,,
        User: {
                "id": 2,
                "firstName": "Fake",
                "lastName": "One",
        },
        ReviewImages: [
                {
                    "id": 1,
                    "url": "image url"
                }
            ],
      },
      optionalOrderedList: [],
    },
    // When on the user's reviews, use the user slice.
    user: {
      3: {
            "id": 3,
            "spotId": 3,
            "userId": 1,
            "review": "Too wet",
            "stars": 1,
        User: {
               "id": 1,
                "firstName": "Demo",
                "lastName": "Lition"
        },
        Spot: {
                "id": 3,
                "ownerId": 3,
                "address": "10 Seaside Lane",
                "city": "City of Atlantis",
                "state": "Atlantis",
                "country": "United States of America",
                "lat": -26.6841201,
                "lng": -122.0173401,
                "name": "Atlantis",
                "price": 7500000,
                "previewImage": "image url"        },
        ReviewImages: [
                {
                    "id": 3,
                    "url": "image url"
                }
            ],
      },
      optionalOrderedList: [],
    },
  },
  bookings: {
    user: {
      3: {
            "id": 3,
            "spotId": 3,
            "userId": 1,
            "startDate": "2023-09-10T00:00:00.000Z",
            "endDate": "2023-09-15T00:00:00.000Z",
        Spot: {
                "id": 3,
                "ownerId": 3,
                "address": "10 Seaside Lane",
                "city": "City of Atlantis",
                "state": "Atlantis",
                "country": "United States of America",
                "lat": -26.6841201,
                "lng": -122.0173401,
                "name": "Atlantis",
                "price": 7500000,
                "previewImage": "image url"
        },
      },
      optionalOrderedList: [],
    },
    // Note here that your responses can actually be different here as well.
    // HINT: What information should you see if you own this spot? (Refer to API Docs).
    spot: {
      1: {
            "id": 1,
            "spotId": 1,
            "userId": 2,
            "startDate": "2023-07-10T00:00:00.000Z",
            "endDate": "2023-12-15T00:00:00.000Z",
      },
      optionalOrderedList: [],
    },
  },
};
```