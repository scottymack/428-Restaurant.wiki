# Project Requirements

## Business Requirements

### Background

InHouse is a mobile platform for restaurants that allows customers to check in to a location and have the complete restaurant experience from their mobile device. When customers check into a restaurant they can see a full menu, order food, and pay their bill all with InHouse. Restaurants will also use InHouse's cloud based web platform to manage their menus, view open tickets, and receive customer comments. InHouse moves the point of sale from large cash registers directly to the customer's mobile device, reducing the need for expensive or complicated equipment.

### Minimum Viable Product

An iOS application that logs in a user to display a list of restaurants. Once connected to a restaurant, the user can view and order off the menu, and pay their bill when they are finished.

A webpage where restaurants will login to manage their menu items, customer tables, and open orders.

### Objectives

* Reduce customer wait time
* Enjoyable menu interaction
* Easy waiter interactions
* Customizable menu creation options
* Seamless ticket management system
* Quick and easy payments

## Functional Requirements

### Major Features

**1. App:**

1. Customer Sign Up and Login  
2. Lists Available Restaurants  
3. Check In At the Restaurant You Are At  
4. View Menu    
5. Order From the Menu    
6. Message or Call For Your Waiter    
7. View Your Current Order and Bill   
8. Pay Your Bill  

**2. Web:**

1. Restaurant Sign Up and Login
2. Add Items to Menu
3. Add Customer to Bill and Table
4. View Messages Sent to Waiter
5. View Open Orders
6. Close Out and Process Customer Tickets

**3. Future Versions:**

1. Restaurant Reviews
2. Restaurant Info Page
3. Reservation System

### Use Cases

**App:**

1. A customer logs in and views a list of Restaurants. They can check in to the restaurant and see a list of options on the restaurant's page.
2. A customer enters a message for their server, requesting additional water. The server sees the comment on the web page and attends to the customer.
3. A customer clicks on the menu option. They are presented with a list of menu items to select from. Selected menu items are added to their ticket to be processed by the kitchen.

**Web:**    

1. A restaurant user visits our landing page and sign up their restaurant up on our service. They are taken to a sign up page where they enter their restaurant information. After signing up, they receive login credentials for their personal restaurant page. 
2. A restaurant user visits their menu page which lists all their menu items. A menu item has a title, description and price. They can press a button to add a new menu item to the list.
3. A restaurant user visits their order page. The order page lists all the current open tickets. A ticket displays what menu items have been ordered, the customer and their notes, and how long the ticket has been open. Closed tickets can also be searched for.

### Software Specifications

**Backend**

LAMP Stack  
Database Diagram  
![](http://i.imgur.com/9mXWDi7.png)

**iOS**  
Developed with Swift  
Restaurant View  
![](http://i.imgur.com/WO50dIt.png)  
Call Server  
![](http://i.imgur.com/ujcBIyR.png)  
Restaurant List  
![](http://i.imgur.com/ooMtay9.png)  

**Web**



