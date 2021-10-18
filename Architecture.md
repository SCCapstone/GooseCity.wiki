# Architecture
1. There will be a traditional shopping website written in Python, using the Mongo Database and React-Bootstrap library and the service is Herokuapp. The Countdown API is our API that we plan to use.

2. Pipenv for Django and npm for React is our package/build manager.

3. Member tasks
* Jiabei he - delopy webpages and Back-end developer.
 
* Weihang - back-end developer and database link.   

* Chenhao Cui: Front-end developer, Web design.

* Zeliang: Back-end developer. Build back-end APIs and MongoDB.

* Xingcheng ren: Front-end developer and database link, Testing the group code.

# System Architecture
1. We use Herokuapp to deploy our web app.

2. We don't use virtual machines to develop web apps. We use multiple URLs to save our web page on the server, when the user needs to go to another page just click that URLS and have data transfer from the server.

3. This web will be a traditional web app, not SPA, Because:

     a)Using SPA will waste a lot of time and effort to “reinvent the wheel”, and will raise the time consuming and 
     relative unnecessarily.


     b)This web app will face all the users which will include those users who just know mouse-clicking, so we are 
     not ready to make the user preferences as part of the workflow.
     Functions, Methods, REST API hooks: <br>
<br>



4. URLs: We're planning on a Traditional webpage that will minimize loading time. We will use multiple URLs to make traversing the site quicker, but will simply push the URL change to history instead of loading pages.
* [https://www.app.buffalobee.com](https://github.com/IvesZ/Design-/blob/main/78fca6cdb98714fb4938b6061495322.png)
* [https://www.app.buffalobee.com/login](https://github.com/Jiabei1208/stockperdiction/blob/master/Screen%20Shot%202021-09-26%20at%208.48.29%20PM.png)
* [https://www.app.buffalobee.com/register](https://github.com/Jiabei1208/stockperdiction/blob/master/Screen%20Shot%202021-09-26%20at%208.46.18%20PM.png)
* [https://www.app.buffalobee.com/#ID](https://github.com/mike3124/production1/blob/main/p2.png)
* [https://www.app.buffalobee.com/shoppingcart](https://github.com/LittlePickle/cart/blob/main/Cart.png)
* [https://www.app.buffalobee.com/checkout](https://github.com/LittlePickle/cart/blob/main/Checkout.png)
* [https://www.app.buffalobee.com/account](https://github.com/1146984342/ffff/blob/main/new.png)
* [https://www.app.buffalobee.com/histoy](https://github.com/IvesZ/Design-/blob/main/6d5348d337711e13991e1041d0559a7.png)

5. Functions, Methods, REST API hooks: <br>
<br>

* addProduct(ProductName, Link, Image, Condition, Free_returns, Prices);<br>

> ProductName: String, Name of products<br>
> Link: String, The ebay link of products.<br>
> Image: String, Images for products.<br>
> Condition: String, Condition of products Brand New or Used.<br>
> Free_returns: boolean, is the product that supports free return.<br>
<br>

* removeProduct(ProductID);<br>

> ProductID: MongoDB Object ID specific to Product findByIdAndDelete(ProductID) will remove product from database.<br>

* editProduct(editedProduct);<br>
>editedProduct: call this function to revise the object of product information
* addAccount(FirstName, LastName,Email,ShippingAddress,PaymentAddress,Role, EmployeeID, DateCreated, Shoppingcart, VerificationToken, passwordHash );<br>

> FirstName: String, the first name of the user.<br>
> LastName: String, the last name of the user.<br>
> Email: String, it was stored by the String to get the users’email.<br>
> ShippingAddress: String, it was stored by the string to get the users’ shippingaddress.<br>
> PaymentAddress: String, it was stored by the string to get the users’ billing address.<br>
> Role: String, it is stored by the string that helps to know the users’ identity, like an admin or a standard user.<br>
> EmployeeID: int, it was stored by the integer to get the users’ EmployeeID.<br>
> DataCreated: String, it was stored by the String. It will help to know when the order was placed.<br>
> ShoppingCart: String[], stored by the array of String to get the users’ products.<br>
> VerificationToken String, it was used to identify the user’s information, like a secret code.
> PasswordHash: String, it was stored by the string that gets the user's Hashed password to be used for logins.
* removeAccount(AccountID );<br>

> AccountID: MongoDB Object ID specific to Account findByIdAndDelete(AccountID) will remove product from database.<br>

* addShoppingCart(AccountID, ProductID );<br>

> AccountID, ProductID: MongoDB Object ID, add Product by it’s id to an account.<br>

* removeShoppingCart( AccountID, ProductID );<br>

> AccountID, ProductID: MongoDB Object ID. Help to get the information of the users that want to remove the product .
> This function will be used to remove the product that used to be stored in arraylist.<br>
* getAllProducts( );<br>

> Used to return all product information.<br>

* getProduct(ProductID);<br>

> ProductID: ID of product. Used to return product information when needed.<br>

* getAccount(AccountID);<br>

> AccountID: ID of account. Used to return a user's account information when needed.

* editAccount(editedAccount);<br>

> Mongo Object containing new customer info. findByIdAndUpdate(editedAccount._id, editedAccount);<br>

* authenticLogin(email, password);<br>

> Passed to a secure service to hash password and compare hashed passwords. Returns the verified login token if passed.<br>

REST API<br>

Products Method<br>
| HTTP Method| Resource| Description|
| --- | --- | --- |
| GET | /product | get all products |
| GET | /product/:id | get product by it’s id |
| POST | /product/:id | Create a new product, update product |
| DELETE | /product/:id | delete product by it’s id |

Account Method<br>
| HTTP Method| Resource| Description|
| --- | --- | --- |
| GET | /account/:id | get account by it’s id |
| POST | /account | Create a new account |
| POST | /account/:id | update an account |
| DELETE | /product/:id | delete account by it’s id |


6. Views: <br>
A) Login Page:
> * Login
> * Create account
> * Forgot username/password
> * Footer

(https://github.com/Jiabei1208/stockperdiction/blob/master/Screen%20Shot%202021-09-26%20at%208.48.29%20PM.png)<br>
Login page for Sign in preview

(https://github.com/Jiabei1208/stockperdiction/blob/master/Screen%20Shot%202021-09-26%20at%208.46.18%20PM.png)<br>
Sign up page.

B) Main Page:
> * **header**
> * Tool bar
> * Products View
> * Footer

(https://github.com/IvesZ/Design-/blob/main/78fca6cdb98714fb4938b6061495322.png)<br>
Main page view

C) Product Page:
> * **header**
> * Tool bar
> * Product View
> * Add Shopping Cart
> * Buy
> * Footer

(https://github.com/mike3124/production1/blob/main/p2.png)<br>
Product page

D) Shopping Cart View:
> * **header**
> * Tool bar
> * Shopping Cart Products View
> * Buy
> * Footer

(https://github.com/LittlePickle/cart/blob/main/Cart.png)<br>
Shopping cart preview

E) Check-out Page View:
> * **header**
> * Check-out View
> * Pay
> * Footer

(https://github.com/LittlePickle/cart/blob/main/Checkout.png)<br>
check-out page

E) User Account View:
> * **header**
> * Tool bar
> * Accounts View
> * Footer

(https://github.com/1146984342/ffff/blob/main/new.png)<br>
User’s account main page <br>
(https://github.com/1146984342/ffff/blob/main/add.png)<br>
User’s address page<br>
(https://github.com/Jiabei1208/stockperdiction/blob/master/3881632704302_.pic.jpg)<br>
Wish List page

E) Histoy View:
> * **header**
> * Tool bar
> * Histoy' Products View
> * Footer

(https://github.com/IvesZ/Design-/blob/main/6d5348d337711e13991e1041d0559a7.png)<br>
Order History

7. **Database Schemas**: Subject to change based on sponsor request.<br><br>
`product = { `<br>
 `ProductName: String,`<br>
 `link: String,`<br>
 `image: String,`<br>
 `condition: String,`<br>
 `free_returns: boolean,`<br>
 `prices: double<br>
`}`<br>


`User = { `<br>
`FirstName: String, `<br>
`LastName: String, `<br>
`Email: String, `<br>
`ShippingAddress: String, `<br>
`PaymentAddress: String, `<br>
`EmployeeID: Number, `<br>
`dateCreated: Date, `<br>
`ShoppingCart: String[], `<br>
`role: String, //Admin (Full functionality), standard user(Database r/w/d functionality but no user creation)? `<br>
`verificationToken: String, //Used for authentication of user`<br>
`passwordHash: String //Hashed password to be used for logins.`<br>
`}`<br>


8.  Common Queries <br>
SELECT - extract specific data from the database (Product info) <br>
DELETE - deletes data from the database (delete user or Product) <br>
INSERT INTO - insert new data into the database (all Product information into database, new customers) <br>
CREATE TABLE - create a table in the database (new tables)
UPDATE - modify a value in an existing table (change Product info, Account info)
