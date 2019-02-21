```
{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "Garden Restaurant",
        price_range: 1,
        description: "French",
        address: "123 Grovey St. San Francisco, CA 94102",
        website: "http://www.Gardenrestaurant.com/",
        phone_number: "415 111-5555",
        dining_style: "Casual Dining",
        dress_code: "Casual",
        neighborhood_id: "1"
      },
      2: {
        id: 2,
        name: "Maple",
        price_range: 4,
        description: "American",
        address: "2444 Random Way San Francisco, CA 94106",
        website: "http://www.Maplerest.com/",
        phone_number: "415 222-3304",
        dining_style: "Fine Dining",
        dress_code: "Business Casual",
        neighborhood_id: "4"
      }
    },
    neighborhoods: {
      1: {
        id: 1,
        name: "Mission" 
      },
      2: {
        id: 2,
        name: "SOMA"
      }
    },
    cuisines: {
      1: {
        id: 1,
        name: "American" 
      },
      2: {
        id: 5,
        name: "Italian"
      }
    },
    restaurant_cuisines: {
      1: {
        id: 1,
        restaurant_id: 3  
      },
      2: {
        id: 2,
        restaurant_id: 5
      }
    },
    reservation_time_slots: {
      1: {
        id: 1,
        start_time: 6,
        end_time: 7,
        party_size: 2,
        user_id: 6,
        restaurant_id: 4 
      },
      2: {
        id: 2,
        start_time: 7,
        end_time: 8,
        party_size: 4,
        user_id: 2,
        restaurant_id: 1
      }
    },
    reviews: {
      1: {
        id: 1,
        rating: 3,
        review_body: "food was mediocre",
        user_id: 2,
        restaurant_id: 4 
      },
      2: {
        id: 2,
        rating: 4,
        review_body: "ambience was good",
        user_id: 7,
        restaurant_id: 8
      }
    },
    users: {
      1: {
        id: 1,
        name: "vanessa",
        email: "vanessa@vanessa.com",
      },
      2: {
        id: 2,
        name: "john",
        email: "johndoe@johndoe.com"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reservationForm: ["reservation time slot cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```