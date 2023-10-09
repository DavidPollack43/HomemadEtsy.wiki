```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Artisan_David",
        email: "David@example.com"
      },
      2: {
        id: 2,
        username: "Ron_Swanson",
        email: "RonTheSwan@example.com"
      }
    },
    products: {
      10: {
        id: 10,
        sellerId: 1,
        title: "Wood Ring",
        description: "Beautifully crafted wood ring with designs of koi.",
        price: 20.50,
        stock_quantity: 5,
        categoryId: 1,
      },
      11: {
        id: 11,
        sellerId: 2,
        title: "Vintage Wooden Table",
        description: "Rustic wooden table from the 1950s.",
        price: 150.00,
        stock_quantity: 2,
        categoryId: 2,
      }
    },
    categories: {
      1: {
        id: 1,
        name: "Jewelry"
      },
      2: {
        id: 2,
        name: "Furniture"
      }
    },
    cartItems: {
      1: {
        id: 1,
        userId: 1,
        productId: 10,
        quantity: 2
      }
    },
    orders: {
      100: {
        id: 100,
        buyerId: 1,
        total_price: 41.00,
        status: "pending"
      }
    },
    orderItems: {
      1: {
        id: 1,
        orderId: 100,
        productId: 10,
        quantity: 2,
        price_at_time_of_purchase: 20.50
      }
    }
  },
  ui: {
    loading: false,
    modal: false
  },
  errors: {
    userErrors: ["Username has already been taken"],
    sessionErrors: ["Incorrect email/password combination"],
    productErrors: ["Title cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```