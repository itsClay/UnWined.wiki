TODO: Sample State

```
{
  entities: {
    wines: {
      1: {
        id: 1,
        vineyard: "Lewis",
        type: "Cabernet Sauvignon",
        location: "Napa, CA",
        year: 2017,
        reviews: [1, 3, 5],
        img_url: "http://s3.amazonaws.com/mscwordpresscontent/top100/wp-content/uploads/2016/11/Bottle_6834173.png",
      },
      2: {
        id: 2,
        vineyard: "Boscarelli",
        type: "Sangiovese",
        location: "Montepulciano, Tuscany",
        year: 2011,
        reviews: [2, 7, 21],
        img_url: "https://static.vinepair.com/wp-content/uploads/2016/12/boscerelli.jpg",
      },
      3: {
        id: 3
        vineyard: "Morgon",
        type: "Gamay",
        location: "Beaujolais, France",
        year: 2014,
        reviews: [5, 8, 21],
        img_url: "https://s3.amazonaws.com/efcheckout/kermitlynch/products/14FBO01-1823.jpg",
      }
    },
    users: {
      1: {
        id: 1,
        username: "wine_enthusiast@yahoo.com",
        reviews: [1, 4, 30]
      }
      2: {
        id: 2,
        username: "drinksmcgee@gmail.com",
        reviews: [2, 39, 101]
      },
      3: {
        id: 3,
        username: "LikeAFineWine@aol.com",
        reviews: [5, 7, 23]
      }
    },
    reviews: {
      1: {
        user_id: 1,
        wine_id: 2
        rating: 5,
        comment: "Delicious",
      },
      2: {
        user_id: 1,
        wine_id: 2
        rating: 4,
        comment: "Simply amazing"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    wines: ["Wine cannot be blank", "Wine already exists"],
  },
  session: {
    id: 1,
    username: "wine_enthusiast@yahoo.com",
  }
}
```
