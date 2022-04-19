``` 
{ 
  entities:
    users: {
        1: {
          id: 1,
          email: 'nobody1@gmail.com',
          name: 'nobody1'
        },
        2: {
          id: 2,
          email: 'nobody2@gmail.com',
          name: 'nobody2'
        },
        3: {
          id: 3,
          email: 'nobody3@gmail.com',
          name: 'nobody3'
        }
    },
    products: {
        1: {
          id: 1,
          name: 'moisturizer',
          description: 'Moisturizer that eliminates wrinkles',
          department: 'health',
          price: 49.99 
        },
        2: {
          id: 2,
          name: 'airpods',
          description: 'apple airpods',
          department: 'electronics',
          price: 129.99 
        },
        3: {
          id: 3,
          name: 'chips',
          description: 'seaweed and salt flavored chips',
          department: 'food',
          price: 9.99
        }
    },
    cart: {
        1: {
          id: 1,
          user_id: 1,
          product_id: 1,
          quantity: 2
        },
        2: {
          id: 2,
          user_id: 2,
          product_id: 2,
          quantity: 1
        },
        3: {
          id: 3,
          user_id: 3,
          product_id: 3,
          quantity: 4
        }
    },
    reviews: {
        1: {
          id: 1,
          user_id: 1,
          product_id: 1,
          body: 'this product sucks',
          rating: 1
        },
        2: {
          id: 2,
          user_id: 2,
          product_id: 2,
          body: 'this product rocks',
          rating: 5
        },
        3: {
          id: 3,
          user_id: 3,
          product_id: 3,
          body: 'this product is okay',
          rating: 3
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Invalid email/password"],
        reviewForm: ["Review can't be blank"]
    },
    session: {currentUserId: 3}
}
``` 