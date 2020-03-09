```javascript 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "alexdeeguz",
                email: "alex@gmail.com",
                passwordDigest: "6629fae49393a05397450978507c4ef1",
                sessionToken: "b4GOKm4pOYU_-BOXcrUGDg"
            },
            2: {
                id: 2,
                username: "cynthiahuang",
                email: "cynthia@gmail.com",
                passwordDigest: "1927fae27102a05397429378507c4ef4",
                sessionToken: "UZLdOkzop70Ddx-IJR0ABg"
            }
        },
        cartItems: {
            11: {
                id: 11,
                productId: 1,
                cartId: 1,
                quantity: 1      
            },
            25: {
                id: 25,
                productId: 2,
                cartId: 1,
                quantity: 3
            }
        },
        cart: {
            1: {
                id: 1,
                userId: 1
            },
            2: {
                id: 2,
                userId: 2
            }
        },
        products: {
            1: {
                id: 1,
                name: "black tanktop",
                price: 39.99,
                description: "aesthetic",
                categoryId: 1
            },
            2: {
                id: 2,
                name: "black shirt",
                price: 29.99,
                description: "smedium",
                categoryId: 2
            }
        },
        categories: {
            1: {
                id: 1,
                name: "tanktop"
            },
            2: {
                id: 2,
                name: "shirt"
            }
        },
        reviews: {
            1: {
                id: 1
                rating: 5,
                body: "gainz",
                userId: 1,
                productId: 1
            }
        }
    },
    errors: {
        login: ["Incorrect username/password combination"]
    },
    session: {
        userId: 1
    }
}