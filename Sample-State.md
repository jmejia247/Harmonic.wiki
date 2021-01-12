```js
{
 entities: {
  user: {
   1: {
    id: 1,
    email: "guitarguru1020@dummymail.com",
    username: "theGuitarGuru",
    shop_id: 2034,
   },
   2: {
    id: 2, 
    email: "lespaulnerd@dummymail.com",
    username: "GibsonLover",
    shop_id: 567,
   },
  },
  forSalePost: {
   id: 21850,
   name: "2008 Gibson les paul",
   price: $1890,
   description: "Gorgeous les paul with AAAA flaming, mahogany body and maple cap. 50's profile neck.",
   imgUrl: "will be using AWS",
   AcceptingOffers: true,
  },
  shop: {
   455: {
    name: "Jose's Gear Baazar",
    gearForSale: [21850],
    reviews: [2112, 543],
    messages: [657],
   },
  },
  offers: {
   1: {
    id: 233,
    price: $1650,
    for_sale_post_id: 21850,
   }, 
  },
  messages: {
   1: {
    id: 657,
    title: "looking to buy 2008 les paul",
    message: "hey i saw your for sale post about the 2008 les paul, im interested but just wondering if the guitar has had any repairs done 
    to it, if i could get some pictures of the headstock that would be great",
    buyer_id: 2,
    seller_id: 1,
   },
  },
  reviews: {
   1: {
    title: "",
    message: "The seller was quick to respond and easy to work with, came to a great deal and the guitar is in perfect condition",
    for_sale_post_id: 21850,
    reviewer_id: 2,
    shop_id: 455,
   },
  },
  cart: {
   1: {
    buyer_id: 2,
    items_ids: [21850]
   },
  },
 },
 ui: {
 },
 errors: {
  login: ["incorrect username and or password"],
  sale_post: ["must have a title and a price", "will you accept offers?"],
  offer: ["offer must have a price"],
  messages: ["messages must have a title and text"],
  review: ["review must have a text"],
 },
 session: {},
}
```