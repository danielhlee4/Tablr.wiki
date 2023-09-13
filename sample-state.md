```js
{
 entities: {
  users: {
  　 4: {
     id: 4,
     first_name: "Calvin",
     last_name: "Watterson",
     email: "spaceman@spiff.com",
     display_name: "foodie42"
    },
  },
  restaurants: {
  　2: {
     id: 2,
     name: "Per Se",
     image_url: "https://picsum.photos/200/300",
     website_url: "https://www.thomaskeller.com/perseny",
     phone: "212-555-5555",
     description: "Per Se offers two prix fixe tasting menus a Tasting of Vegetables or the Chef’s Tasting Menu, which changes daily.",
     cuisine: "American",
     expense: 4,
     address: "59 Columbus Circle",
     neighborhood: "Hell's Kitchen",
     price_range: 4
    }
  },
  reservations: {
  　9: {
     id: 9,
     confirmed_guest: 4,
     restaurant_id: 2,
     party_size: 4,
     date: "11/11/2023",
     time: "7:30 pm",
     occasion: "birthday",
     created_at: "11/04/2023",
     updated_at: "11/09/2023"
    },
  },
  reviews: {
  　21: {
     id: 21,
     overall_rating: 4,
     food_rating: 5,
     service_rating: 4,
     ambiance_rating: 5,
     value_rating: 3,
     body: "The foie gras was amazing but the caviar was just eh",
     reservation_id: 9,
     created_at: "11/12/2023",
     updated_at: "12/13/2023"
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