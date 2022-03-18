```js
{
    entities: {
        users: {
            1: {
              
                id: 1,
                firstName: "Rick",
                lastName: "Morty",
                email: "rickandmorty@email.com"
            },
            2: {
                id: 2,
                firstName: "Steph",
                lastName: "Curry",
                email: "stephcurry@email.com"
            },
            3: {
                id: 3,
                firstName: "John",
                lastName: "Smith",
                email: "johnsmith@email.com"
            },
            4: {
                id: 4,
                firstName: "Chuck",
                lastName: "Norris",
                email: "chucknorris@email.com",
            }
        },
        businesses: {
            1: {
                id: 1,
                name: "Paddy's Pub",
                category: "Bar",
                address: "123 Sunny Ave",
                city: "Philadelphia",
                state: "PA",
                zipCode: 00000,
                phoneNumber: 1234567890,
                website: "www.paddyspub.com"
            },
            2: {
                id: 2,
                name: "Pizza My Heart",
                category: "Pizza",
                address: "123 Fake St",
                city: "Emeryville",
                state: "CA",
                zipCode: 00000,
                phoneNumber: 9876543210,
                website: "www.pizzamyheart.com"
            }
        },
        reviews: {
            1: {
                id: 1,
                authorId: 1,
                businessId: 1,
                body: "They have a great selection of beers! Would definitely come back here",
                rating: 5
            },
            2: {
                id: 2,
                authorId: 2,
                businessId: 2,
                body: "Pizza was cold...",
                rating: 1
            },
            3: {
                id: 3,
                authorId: 4,
                businessId: 2,
                body: "The service was great. The food, not so much",
                rating: 2
            }
        },
        session: {
            currentUserId: 1
        },
        errors: {
            login: ["Incorrect username/password. Please try again"]
        },
        UI: { 
            loading: true/false 
        }
    }
}
```