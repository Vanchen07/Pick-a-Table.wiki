```
{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "",
        price_range: ,
        description: "",
        address: "",
        website: "",
        phone_number: "",
        dining_style: "",
        dress_code: "",
        neighborhood_id: ""
      },
      2: {
        id: 2,
        name: "",
        price_range: ,
        description: "",
        address: "",
        website: "",
        phone_number: "",
        dining_style: "",
        dress_code: "",
        neighborhood_id: ""
      },
      3: {
        id: 3,
        name: "",
        price_range: ,
        description: "",
        address: "",
        website: "",
        phone_number: "",
        dining_style: "",
        dress_code: "",
        neighborhood_id: ""
      }
    },
    neighborhoods: {
      11: {
        id: 11,
        name: "" 
      },
      25: {
        id: 25,
        name: ""
      }
    },
   cuisines: {
      11: {
        id: 11,
        name: "" 
      },
      25: {
        id: 25,
        name: ""
      }
    },
   restaurant_cuisines: {
      11: {
        id: 11,
        restaurant_id:  
      },
      25: {
        id: 25,
        restaurant_id:
      }
    },
    operation_hours: {
      11: {
        id: 11,
        day_of_week: ,
        opening_hour: ,
        closing_hour: ,
        restaurant_id: 
      },
      25: {
        id: 25,
        day_of_week: ,
        opening_hour: ,
        closing_hour: ,
        restaurant_id:
      }
    },
    reservation_time_slots: {
      11: {
        id: 11,
        start_time: ,
        end_time: ,
        party_size: ,
        user_id: ,
        restaurant_id: 
      },
      25: {
        id: 25,
        start_time: ,
        end_time: ,
        party_size: ,
        user_id: ,
        restaurant_id:
      }
    },
    reviews: {
      11: {
        id: 11,
        rating: ,
        review_body: ,
        user_id: ,
        restaurant_id: 
      },
      25: {
        id: 25,
        rating: ,
        review_body: ,
        user_id: ,
        restaurant_id: 
      }
    },
    users: {
      11: {
        id: 11,
        name: ,
        email: ,
        password_digest: ,
        session_token: 
      },
      25: {
        id: 25,
        rating: ,
        review_body: ,
        user_id: ,
        restaurant_id: 
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```