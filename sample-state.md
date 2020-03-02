``` ...javascript 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "alexdeeguz",
                email: "alex@gmail.com",
                password_digest: "6629fae49393a05397450978507c4ef1",
                session_token: "b4GOKm4pOYU_-BOXcrUGDg"
            },
            2: {
                id: 2,
                username: "cynthiahuang",
                email: "cynthia@gmail.com",
                password_digest: "1927fae27102a05397429378507c4ef4",
                session_token: "UZLdOkzop70Ddx-IJR0ABg"
            }
        },
        cartItems: {
            11: {
                id: 11,
                product_id: 1,
                cart_id: 1,
                quantity: 1      
            },
            25: {
                id: 25,
                product_id: 2,
                cart_id: 1,
                quantity: 3
            }
        },
        cart: {
            1: {
                id: 1,
                user_id: 1
            },
            2: {
                id: 2,
                user_id: 2
            }
        },
        products: {
            1: {
                id: 1,
                name: "black tanktop",
                price: 39.99,
                description: "aesthetic",
                category_id: 1
            },
            2: {
                id: 2,
                name: "black shirt",
                price: 29.99,
                description: "smedium",
                category_id: 2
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
                user_id: 1,
                product_id: 1
            }
        }
    },
    errors: {
        login: ["Incorrect username/password combination"]
    }
} ```