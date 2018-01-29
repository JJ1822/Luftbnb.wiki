# Proposed Sample State

```js

{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: "jay",
        img_url: "http://imgur.com/",
        hosted_spot: [5, 6],
        rented_spot: [1, 9],
        authored_review: [8, 7],
      },
      3: {
        id: 3,
        fist_name: "lindsey",
        img_url: "http://imgur.com/",
        hosted_spot: [7, 8],
        rented_spot: [9, 24],
        authored_review: [21, 14],     
      }
    },
    spots: {
      4: {
        id: 4,
        name: "Sennacy",
        city: "houston",
        state: "texas",
        country: "united states",
        roomtype: "entire home",
        price: "125",
        description: "..text...",
        amenities: "wifi",
        num_guests: 4,
        num_beds: 2,
        num_bedrooms: 2,
        renters: [3, 5, 4],
        reviews: [1, 7, 5],
        img_url: "http://imgur.com/",
      }
    },
    reviews: {
      5: {
        id: 5,
        body: "It was great.",
        spot_id: 2,
        author_id: 3
      }
  },
  ui: {
    loading: false/true
  },
  errors: {
    session: ["Invalid credentials."],
    post_form: ["Title or body cannot be blank."],
    comment_form: ["Body cannot be blank."]
  },
  session: {
    currentUser:{
      id: "1",
      first_name: "jay",
      img_url: "http://imgur.com/"
    }
  }
}

```