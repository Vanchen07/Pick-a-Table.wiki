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
        openingHour: 11:30,
        closingHour: 21:00,
        neighborhoodId: "1",
        cuisineId: 4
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
        openingHour: 17:30,
        closingHour: 23:30,
        neighborhoodId: "4",
        cuisineId: 2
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
    reservations: {
      1: {
        id: 1,
        partySize: 2,
        userId: 6,
        restaurantId: 4,
        timeSlotId: 5 
      },
      2: {
        id: 2,
        partySize: 4,
        userId: 2,
        restaurantId: 1,
        timeSlotId: 1
      }
    },
    timeSlots: {
      1: {
        id: 1,
        startTime: 6:00  
      },
      2: {
        id: 2,
        startTime: 5:00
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
        firstName: "vanessa",
        lastName: "abc"
        email: "vanessa@vanessa.com",
      },
      2: {
        id: 2,
        firstName: "john",
        lastName: "doe"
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