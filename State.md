```
{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "Garden Restaurant",
        priceRange: 1,
        description: "French",
        address: "123 Grovey St. San Francisco, CA 94102",
        website: "http://www.Gardenrestaurant.com/",
        phoneNumber: "415 111-5555",
        diningStyle: "Casual Dining",
        dressCode: "Casual",
        neighborhoodId: "1"
      },
      2: {
        id: 2,
        name: "Maple",
        priceRange: 4,
        description: "American",
        address: "2444 Random Way San Francisco, CA 94106",
        website: "http://www.Maplerest.com/",
        phoneNumber: "415 222-3304",
        diningStyle: "Fine Dining",
        dressCode: "Business Casual",
        neighborhoodId: "4"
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
        restaurantId: 3  
      },
      2: {
        id: 2,
        restaurantId: 5
      }
    },
    operationHours: {
      1: {
        id: 1,
        dayOfWeek: 6,
        openingHour: 12:00,
        closingHour: 23:00,
        restaurantId: 4 
      },
      2: {
        id: 2,
        dayOfWeek: 6,
        openingHour: 9:00,
        closingHour: 21:00,
        restaurantId: 1
      }
    },
    reservationTimeSlots: {
      1: {
        id: 1,
        startTime: 6,
        endTime: 7,
        partySize: 2,
        userId: 6,
        restaurantId: 4 
      },
      2: {
        id: 2,
        startTime: 7,
        endTime: 8,
        partySize: 4,
        userId: 2,
        restaurantId: 1
      }
    },
    reviews: {
      1: {
        id: 1,
        rating: 3,
        reviewBody: "food was mediocre",
        userId: 2,
        restaurantId: 4 
      },
      2: {
        id: 2,
        rating: 4,
        reviewBody: "ambience was good",
        userId: 7,
        restaurantId: 8
      }
    },
    users: {
      1: {
        id: 1,
        name: "vanessa",
        username: "vanessa123"
        email: "vanessa@vanessa.com",
      },
      2: {
        id: 2,
        name: "john",
        username: "john123"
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