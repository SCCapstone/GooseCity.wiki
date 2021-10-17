# Architecture
1. There will be a traditional shopping cart website Written in Python, using the Mongo Database and React-Boostrap library and the service is Herokuapp.Countdown API is our API that plan to use.

2. Pipenv for Django and npm for React is our package/build manager.

3. 

# Webapp System Architecture
1. We use Herokuapp to deploy our webapp.

2. We don't use virtual machines to develop website.

3. Functions, Methods, REST API hooks: <br>
<br>




4. Views: <br>
A) Login Page:
> * Login
> * Create account
> * Forgot username/password
> * Footer

B) Main Page:
> * **header**
> * Tool bar
> * Products View
> * Footer

C) Product Page:
> * **header**
> * Tool bar
> * Product View
> * Add Shopping Cart
> * Buy
> * Footer

D) Shopping Cart View:
> * **header**
> * Tool bar
> * Shopping Cart Products View
> * Buy
> * Footer

E) Check-out Page View:
> * **header**
> * Check-out View
> * Pay
> * Footer

E) User Account View:
> * **header**
> * Tool bar
> * Accounts View
> * Footer

E) Histoy View:
> * **header**
> * Tool bar
> * Histoy' Products View
> * Footer

5. **Database Schemas**: Subject to change based on sponsor request.<br><br>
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


6.  Common Queries <br>

