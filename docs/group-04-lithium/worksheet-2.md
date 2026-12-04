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
| 1 | Dromer | A dormitory resident who browses the menu, places food or drink orders, pays digitally, and claims food at the dorm lobby. |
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
| 4 | Order Iteam | references | Menu Item |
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
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** __________________________________

**Purpose:**  
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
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

### Class No. 2

**Class Name:** __________________________________

**Purpose:**  
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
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
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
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
