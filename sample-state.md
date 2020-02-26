# Sample State
```js
{
    
    entities: {
        users: {
            11: {
                id: 11,
                fname: "Andy",
                email: "investrboi@gmail.com",
                savedHomes: [1, 3], 
                cart: [3, 4]     
            }
        },
        houses: {
            5: {
                id: 5,
                address: "4014 Oakshire Cv Memphis, TN 38109",
                latitude: 50.39434344,
                longitude: -30.43543535,
                bedrooms: 3,
                baths: 2,
                openHouse: true,
                neighborhood: 4.5,
                totalReturn: 24958,
                currentRent: 730,
                capRate: 9.67,
                yrBuilt: 1967,
                price: 100424
                
            },
            11: {
                id: 11,
                address: "2154 Skyview Dr Fayetteville, NC 28304",
                latitude: 60.39434344,
                longitude: -30.43543535,
                bedrooms: 10,
                baths: 20,
                openHouse: true,
                neighborhood: 4.5,
                totalReturn: 24958,
                currentRent: 730,
                capRate: 9.67,
                yrBuilt: 1977,
                price: 100424

            }
        }
    },

    ui: {
      loading: true/false
    },

    errors: {
      login: ["Incorrect username/password combination"],
      search: ["No results found"],
    },

    session: { 
        
        currentUserId: 11 
    
    }
}

```