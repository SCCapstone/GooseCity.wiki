# System Architecture
1. 

2. 

3. Functions, Methods, REST API hooks: <br>
<br>




4. Views: <br>
A) Login Page:
> * Login
> * Create account
> * Forgot username/password
> * Footer

B) Main Page:
> * **Customer Table**
> * **Analytical View**
> * Detailed View
> * Edit View
> * Delete Window
> * Footer

5. **Database Schemas**: Subject to change based on sponsor request.<br><br>
`Customer = { `<br>
 `CompanyName: String,`<br>
 `ContactName: String,`<br>
 `Email: String,`<br>
 `LastPurchase: Date,`<br>
 `Purchases: [{`<br>
    `type: mongoose.Schema.ObjectId,`<br>
    `ref: 'purchase',`<br>
    `required: false,`<br>
  `}]`<br>
`}`<br>


`Purchase = {` <br>
`Amount: Number,`<br>
`Items: [String],`<br>
`Date: Date,`<br>
`Customer: {`<br>
    `type: mongoose.Schema.ObjectId,`<br>
    `ref: 'customer',`<br>
    `required: true,`<br>
`}`<br>
`Status: String, //Ordered, Processing, Delivered, etc... `<br>
`}`<br>


`User = { `<br>
`FirstName: String, `<br>
`LastName: String, `<br>
`Email: String, `<br>
`EmployeeID: Number, `<br>
`dateCreated: Date, `<br>
`role: String, //Admin (Full functionality), IT(User management), standard user(Database r/w/d functionality but no user creation)? `<br>
`verificationToken: String, //Used for authentication of user`<br>
`passwordHash: String //Hashed password to be used for logins.`<br>
`}`<br>


6.  Common Queries <br>

