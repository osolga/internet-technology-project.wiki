# Backend Implementation

1. [Entities and Interfaces](#Entities)
2. [Controller](#Controller)
3. [Endpoints](#Endpoints)
4. [Services](#Services)

## Entities and Interfaces<a name="Entities"></a>

### Used Entities
* Customer

The cumstomer Entity has the expected attributes of Id, name, email and password. Additionally, we have a username, mobile and address which could be used in future expansions in case of a forum as well as mailing the customer brochures.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Entities/Customer_attributes.png)

The next two attributes are both one-to-many connections one of which is the reservation a customer has and the other the bills for a customer. The reservation entity which we will see later is fully implemented while the bill entity has no input connections.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Entities/Customer_mapping.png)

* Reservation

Each reservation has four attributes besides the id. The number of people expected, the day the reservation is for, which customer made the reservation as well as which table is reserved. Both other entities appearing in Reservation are mapped many-to-one from this side since a reservation can only have 1 table and 1 customer.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Entities/Reservation.png)

For a reservation to be made we restricted for the beginning that only one reservation can be made per day for a customer and to later check that we had to implement the following Query:

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Entities/ReservationQuery.png)

* BarTable

BarTable is a simple Entity with the attributes id, the amount of seats there are and the list of reservations its used in.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Entities/BarTable.png)

To make a successful reservation we have to make sure that there is a free table to get a list of them this Query was used:

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Entities/BarTableQuery.png)

### Unused Entities

The following Entities exist in our database but are not in use since we hadn't had enough time to implement features where they can be used.

* Admin

Would allow employees of the bar to look up information or make changes to it.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Entities/Admin.png)

* Bills

Would allow a customer to see his weekly tab he had with the bar and pay it. Every daily order he had is a sub entity.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Entities/Bills.png)

* BarOrders

The accumulated orders of a customer in one evening. Also showing the items ordered.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Entities/BarOrder.png)

* Menu Items

Items on the menu that can be in an order.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Entities/menuItem.png)

## Controller<a name="Controller"></a>

* Index Controller

The index controller allows the navigation on the sites that also allow to be seen while not logged in. The index page just redirects to the profile or the base view depending if the user is logged in. Menu is just the additional view for the menu.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Controller/Index.png)

* Reservation Controller

Simple Controller to show either a reservation overview or to make a new reservation.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Controller/ReservationController.png)

* Customer Controller

The mapping for the customer/user. Mostly standard only special is that our login/register page are the same html and that the page that shows the profile uses the get profile to show information.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Controller/CustomerController.png)

## Endpoints<a name="Endpoints"></a>

At the moment we only have one endpoint. The endpoit for reservations. Some of the mappings are also not actually used at the moment and are set in place for a future expansion of features. Feaures we actually use are the PostMapping, GetMapping for all and the DeleteMapping.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Endpoint/POSTGET.png)
![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Endpoint/Delete.png)

The GetMapping for single Reservations and the PutMapping are not yet used since we dont show single reservations as well as we don't allow reservations to be edited atm.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Endpoint/Other.png)

## Services<a name="Services"></a>

* Customer Service

The customer service only has 2 methods. The saveCustomer which can be used to save changes to an existing customer or to save a new customer. the other is used to get the currently logged in customer.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Services/CustomerService.png)

* Reservation Service

The reservation Service allows us to manipulate the entries of the reservation entities. We can delete reservations, find reservations by Id (not currently used), find all reservations and like with the customer service save reservations here called editReservation. The editReservation method can work for both new Reservations as well as editing existing ones (tough this is not implemented). 
The edit reservation works like this: first it checks if the form filled out is a valid reservation. Then it checks if the customer has already made a reservation on this day since we only allow one per day. If the customer has already one it throws an exception otherwise it saves the current customer as the customer of the reservation.
Then we check if there are any free tables on that day by letting the barTableRepository give us a list of BarTables that are not in the reservationTime of the chosen reservation. If the list is empty there are no free tables and an exception is thrown. If there is we take this list and assign the first entry to the reservation.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Services/ReservationService.png)

Also we construct our Tables in the database here.

![](https://github.com/osolga/internet-technology-project/blob/main/images/Backend/Services/ConstructTables.png)