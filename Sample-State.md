```
{
  entities: {
    Listing: {
      1: {
        id: 1,
        title: "Whiterun",
        description: "City of Whiterun, home of the strong Nords."
        guests: 4,
        benches: 25,
        power_rack: 25,
        deadlift_platform: 25,
        price: 25,
        location: "Skyrim",
        longitude: 10.968157,
        latitude: 18.223917
        host_id: 25
        review_id: [1]

      },
      2: {
        id: 2,
        title: "Riften",
        description: "City of Riften, home of the swift theives."
        guests: 2,
        benches: 15,
        power_rack: 5,
        deadlift_platform: 25,
        price: 50,
        location: "Riften, Skyrim",
        longitude: 10.968157,
        latitude: 18.223917
        host_id: 1
        review_id: [25]
      },
      3: {
        id: 3,
        title: "Winterhold",
        description: "City of Winterhold, home of the wise mages."
        guests: 4,
        benches: 1,
        power_rack: 0,
        deadlift_platform: 0,
        price: 15,
        location: "Winterhold, Skyrim",
        longitude: 19.968157,
        latitude: 18.223917
        host_id: 1;
        review_id: [25]
      }
    },
    Users: {
      1: {
        id: 1,
        fname: "Marvin",
        lname: "Ma",
        email: "lifts2lift@gmail.com", 
        review_ids: [1],
        booking_ids: [10],
        listing_ids: [2, 3],
        messages_id: [1,25]
      },
      25: {
        id: 25,
        fname: "Todd",
        lname: "Howard",
        email: "WaitForIt@gmail.com",
        review_ids: [2, 3],
        booking_ids: [11],
        listing_ids: [1],
        messages_id: [1,25]
      }
    },
    Bookings: {
      10: {
        listingId: 1,
        startDate: 12/25/2019,
        endDate: 12/31/2019,
        guest_id: 1,
      },
      11: {
        listingId: 2,
        startDate: 12/25/2019,
        endDate: 12/31/2019,
        guest_id: 25,
      },
      12: {
        listingId: 3,
        startDate: 12/25/2019,
        endDate: 12/31/2019,
        guest_id: 25,
      }
    },
    Reviews: {
      1: {
        id: 1,
        user_id: 1
        listing_id: 1
        body: "Too many feuds in the gym."
      },
      2: {
        id: 2,
        user_id: 25
        listing_id: 2
        body: "I had my wallet stolen here! And the staff didn't do anything about it."
      },
      3: {
        id: 3,
        user_id: 25
        listing_id: 3
        body: "Not as advertised, most equipment were either broken or in major disrepair."
        }
      },
      Messages: {
        1: {
          id: 1,
          user_id: 1
          host_id: 1
          body: "Hi!"
        },
        2: {
          id: 2,
          user_id: 25
          host_id: 1
          body: "Hey I'm upset!"
        },
        3: {
          id: 3,
          user_id: 25
          host_id: 1
          body: Got a lawsuit on your hands with all this bad stuff, buddy"
          }
        },
  },
  errors: {
    login: ["Please enter a valid email"],
    password_blank: ["Please enter a password"],
    password_min: ["Please enter a password of at least 6 characters"],
    password_incorrect: ["Incorrect password"],
    email_invalid: ["Email must be a valid address"],
    email_incorrect: ["There is no account associated with this email"]
  },
  session: (
    { currentUserId: 1}
  )
}

```