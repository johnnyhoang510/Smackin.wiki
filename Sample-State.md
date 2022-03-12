```{
    entities: {
        users: {
            1: {
              
                id: 1,
                first_name: "Rick",
                last_name: "Morty",
                email: "rickandmorty@email.com",
                review_ids: [1, 2]
            },
            2: {
                id: 2,
                first_name: "Steph",
                last_name: "Curry",
                email: "stephcurry@email.com"
            },
            3: {
                id: 3,
                first_name: "John",
                last_name: "Smith",
                email: "johnsmith@email.com",
                review_ids: [3, 4]
            },
            4: {
                id: 4,
                first_name: "Chuck",
                last_name: "Norris",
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
                zip_code: 00000,
                phone_number: 1234567890,
                website: "www.paddyspub.com",
                review_ids: [1, 2]
            },
            2: {
                id: 2,
                name: "Pizza My Heart",
                category: "Pizza",
                address: "123 Fake St",
                city: "Emeryville",
                state: "CA",
                zip_code: 00000,
                phone_number: 9876543210,
                website: "www.pizzamyheart.com",
                review_ids: [3]
            }
        },
        reviews: {
            1: {
                id: 1,
                author_id: 1,
                business_id: 1,
                body: "They have a great selection of beers! Would definitely come back here",
                rating: 5
            },
            2: {
                id: 2,
                author_id: 2,
                business_id: 2,
                body: "Pizza was cold...",
                rating: 1
            },
            3: {
                id: 3,
                author_id: 4,
                business_id: 2,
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