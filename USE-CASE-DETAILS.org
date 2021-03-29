Use Case details:

___**********Title: Login**********___

Actor: User

Scenario:

1.	The user needs to sign up. User will need a username, email, and password to sign up
2.	Then the user can log in with an email and password.

Exception: 

1.	No database connection.
2.	Required page not found.

Precondition:

1. User needs to sign up.
2. URL of "login" page from the web browser. 

Postcondition:

1. Successful: Logging in to the system.
2. Unsuccessful: Stay on the same page showing invalid email and password.
3. Exception: Stay on the same page if possible.





Title: Homepage

Actor: User

Scenario:

1. The user can see all the products with the price on the homepage.
2. There will be added to the cart button beside every product. Each item you add to your cart will be added to the user cart.
3. The user will see the product details like product name, price, and category.


Exception: 

1.	No database connection.
2.	Required page not found.
3.	Too much user at the same time can cause server traffic.

Precondition:

1. The user needs to log in and sign up to come to the homepage.
2. The users have an internet connection.
3. URL of "Homepage" page from the web browser.

Postcondition:

1. Successful: The user will select the items successfully.
2. Unsuccessful: If the cart is empty, users can not proceed to place an order.
3. Exception: Stay on the same page if possible.




Title: Cartlist

Actor: User

Scenario:

1. Cart holds the items that the user chooses. 
2. User can remove an item by selecting the delete button.


Exception: 

1.	No database connection.
2.	Required page not found.
3.	Too much user at the same time can cause server traffic.

Precondition:

1.	The user needs to log in and sign up to come to the homepage.
2.	The user will add each item to the user cart.
3.	The users have an internet connection.
4.	URL of the "Cartlist" page from the web browser.


Postcondition:

1. Successful: The user will delete the cart successfully and place the order.
2. Unsuccessful: If the cart is empty, users can not proceed to place an order.
3. Exception: Stay on the same page if possible.




Title: Order Now

Actor: User

Scenario:

1. The user will see the total price and the delivery methods. 
2. The user will pay in cash on delivery and online. 
3. The user will add comments in the comment box. 
4. After that user click the order now button, and then the order will be placed.


Exception: 
1.	No database connection.
2.	Required page not found.


Precondition:
1.	The user needs to log in and sign up to come to the homepage.
2.	The user will add each item to the user cart.
3.	URL of the "Order now" page from the web browser.

Postcondition:

1. Successful: The user will order successfully.
2. Unsuccessful: If the user does not select the payment method, he/she will not order.
3. Exception: Stay on the same page if possible.




Title: My ORDER

Actor: User

Scenario:

1.	User will see their order history by going into my order page.
2.	User will see their order items, payment details, categories, addresses.

Exception: 

1.	No database connection.
2.	Required page not found.

Precondition:

1.	The user needs to log in and sign up to come to the homepage.
2.	The user will add each item to the user cart.
3.	The user will order the items
4.	URL of the "My ORDER" page from the web browser.

Postcondition:

1. Successful: The user will see my order page successfully.
2. Unsuccessful: If the user does not place the order, he/she will not see my order page.
3. Exception: Stay on the same page if possible.




Title: LogOut

Actor: User

Scenario:

1.	The user will log out of the system.

Exception: 

1.	No database connection.
2.	Required page not found.

Precondition:

1.	The user needs to log in and sign up to come to the system.
2.	The user will add each item to the user cart.
3.	The user will order the items.

Postcondition:

1. Successful: The user will logout successfully.
2. Exception: Stay on the same page if possible.

