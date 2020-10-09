```js
{
    entities: {
        users:{
            1: {
                id: 1,
                    username: test1,
                },
            2: {
                id: 1,
                    username: test2,
                },
        },
        reviews: {
            1: {
                id: 1,
                    book: "The Road to Character",
                        body: "this was one of the books I've ever read!",
                            averageRating: 3.75,
                },
            2: {
                id: 2,
                    book: "Principles",
                        body: "Ray Dalio blew my mind away",
                            averageRating: 4.5,
                },
        },
        books: {
            1: {
                id: 1,
                    title: "The Road to Character",
                    author: "David Brooks",
                    isbn: 9780812993257,
                    description: "Blending psychology, politics, spirituality, and confessional, The Road to Character provides an opportunity for us to rethink our priorities, and strive to build rich inner lives marked by humility and moral depth."
                },
            2: {
                id: 2,
                    title: "Principles",
                        author: "Ray Dalio",
                            isbn: 1234567900,
                                description: "Investing in your life"
            },
        userBooks: {
            1: {
                id: 1,
                userId: 1,
                bookId: 1,
                reviewed?: F,
                read?: F,
            },
            2: {
                id: 2,
                userId: 2,
                bookId: 2,
                reviewed?: T,
                read?: F,
            }
        }
    },
    ui: {
        loading: true / false,
        modal: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 25 }
}
```