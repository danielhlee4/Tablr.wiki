```js
{
 entities: {
  users: {
  　 4: {
     id: 4,
     firstName: "Calvin",
     lastName: "Watterson",
     email: "spaceman@spiff.com",
     displayName: "foodie42"
    },
  },
  restaurants: {
  　2: {
     id: 2,
     name: "Per Se",
     imageUrl: "https://picsum.photos/200/300",
     websiteUrl: "https://www.thomaskeller.com/perseny",
     phone: "212-555-5555",
     description: "Per Se offers two prix fixe tasting menus a Tasting of Vegetables or the Chef’s Tasting Menu, which changes daily.",
     cuisine: "American",
     expense: 4,
     address: "59 Columbus Circle",
     neighborhood: "Hell's Kitchen",
     priceRange: 4
    }
  },
  reservations: {
  　9: {
     id: 9,
     confirmedGuest: 4,
     restaurantId: 2,
     partySize: 4,
     date: "11/11/2023",
     time: "7:30 pm",
     occasion: "birthday",
     createdAt: "11/04/2023",
     updatedAt: "11/09/2023"
    },
  },
  reviews: {
  　21: {
     id: 21,
     overallRating: 4,
     foodRating: 5,
     serviceRating: 4,
     ambianceRating: 5,
     valueRating: 3,
     body: "The foie gras was amazing but the caviar was just eh",
     reservationId: 9,
     createdAt: "11/12/2023",
     updatedAt: "12/13/2023"
    }
  },
 },
 ui: {
  modal: true/false
  loading: true/false,
 },
 errors: {
  login: ["Invalid username or password. Please try again."],
  submitForm: ["Please fill in all required fields."]
 },
 session: { 
  currentUser: {
     id: 7,
     email: "susie@derkins.com"
     }
  }
}
```