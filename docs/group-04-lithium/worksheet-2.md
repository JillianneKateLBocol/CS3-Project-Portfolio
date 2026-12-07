# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:** 

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 | Dormer | A dormitory resident who browses the menu, places food or drink orders, pays digitally, and claims food at the dorm lobby. |
| 2 | Canteen Staff | A canteen worker who reviews incoming orders, confirms orders, prepares the food, and delivers the food to the dorm lobby. |
| 3 | Menu Item | A food or drink option shown on the site with details like name, price, and availability. |
| 4 | Order | A record of the food and drink items chosen by the dormer for the weekend, along with its status and delivery details. |
| 5 | Order Item | A specific menu item and quantity inside the order. |
| 6 | Digital Payment | A digital payment record and receipt submitted by a dormer for an order. |
| 7 | Notification | An alert/status update shown to the dormer when an order is confirmed or being processed. |
| 8 | Lobby Delivery | A batch or record of confirmed orders dropped off at the dorm lobby for pickup. |
| 9 |  | |
| 10 | | |

### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 | Dormer | Browses / Selects | Menu Item |
| 2 | Dormer | Creates / Submits | Order |
| 3 | Order | contains | Order Item |
| 4 | Order Item | references | Menu Item |
| 5 | Dormer | submits | Digital payment |
| 6 | Canteen Staff | confims / processes | Order |
| 7 | Order | triggers | Notification |
| 8 | Canteen Staff | schedules / completes | Lobby delivery |

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 | Dormer | A person, who is a dormitory resident, that orders from the menu, pays for it digitally, and claims the order from the dorm lobby. |
| 2 | Canteen Staff | The person, who works within the canteen, confirms the dormer's order, prepares the order, and delivers the order. |
| 3 | Order | A list of foods and drinks that was selected by a dormer. |
| 4 | Menu Item | The food and drink options shown in the menu. |
| 5 | | |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** 
Dormer

**Purpose:**  
For the dormer to make his/her order and the program can show if it has been paid for and store the order in the program.

#### Attributes

| Attribute | Description |
|---|---|
| Name | The name of the dormer. |
| Student ID | The student ID number of the dormer. |
| Order | A list of food and drinks that the dormer selected. |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| Place_Order | Selects a food or drink from the list of menu items. |
| Pay | Pays for the order. |
| Claimed_Order | Confirms if a dormer has claimed his/her order.|
| | |

---

### Class No. 2

**Class Name:** 
Canteen Staff

**Purpose:**  
For the canteen staff to keep track of the orders and to update status of the orders.

#### Attributes

| Attribute | Description |
|---|---|
| Name | Name of the canteen staff.|
| List_Orders | The list of orders from the dormers. |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| Confirm_Order | Confirm a order that can be made |
| Update_StatusOrder | Update the status of an order so that the dormer can be updated. |
| Deliver_Orders | Send a notification to the dormer to update that their orders are ready to claim. |
| | |

---

### Class No. 3

**Class Name:** 
Order

**Purpose:**  
To organize the orders made by the dormers and keep track of their status.

#### Attributes

| Attribute | Description |
|---|---|
| Status | To keep track if the order is being prepared, is already prepared, or has been delivered. |
| Order_number | Number used to identify orders.|
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| `update_status()` | Changes the current status of the order (e.g., from "being prepared" to "already prepared" or "delivered"). |
| `get_status()` | Returns or displays the current preparation/delivery status of the order. |
| `get_order_number()` | Retrieves the unique identification number assigned to the order. |
| `display_order_details()` | Outputs a summary of the order, including its `Order_number` and current `Status`. |
| `cancel_order()` | Marks the order as canceled if it has not yet been delivered. |
---

### Class No. 4

**Class Name:** 
Menu Item

**Purpose:**  
To keep track of an item's availability.

#### Attributes

| Attribute | Description |
|---|---|
| Name | The name of the food or drink. |
| Stock | How much of the item is available. |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 |Dormer|Association|Order|Dormer places, pays, and claims and order|
| 2 |Canteen Staff |Association|Order|Canteen staff confirms and delivers the order|
| 3 |Order|Aggregation|Menu Item|An order is a group of menu items, but the items are still independent|
| 4 |Dormer|Association|Menu Item|Dormers select menu items for their order|
| 5 | | | | |
| 6 | | | | |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
