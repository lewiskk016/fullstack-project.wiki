```js
{
 entities: {
    users: {
        1: {
           id: 1,
           email: 'abc@abc.com',
           name: "Alex"
        }
        2: {
           id: 2,
           email: 'zyx@zyx.com',
           name: "Zack"
        }
    },
    items: {
        1: {
           id: 1,
           name: shoes, 
           price: 100,
           userId: 4,
           reviewID: 1
        }
        2: {
           id: 2,
           name: shirt, 
           price: 25,
           userId: 4,
           reviewID: 2
        }
     },
     shoppingCart: {
        1: {
           id: 1,
           userId: 3,
           itemId: 4,
           reviewID: 2
        }
        2: {
           id: 2,
           userId: 5,
           itemId: 2,
           reviewID: 4
        }
      },
      reviews: {
      1: {
         id: 1,
         userId: 2,
         itemId: 3,
         date: 05/22/2023,
         body: "This product is really good"
       }
       2: {
         id: 2,
         userId: 3,
         itemId: 5,
         date: 05/20/2023,
         body: "This product is really bad"
       }
      };
           
    errors: {
    login: ['Incorrect login information, please try again']
  

 }
   



```