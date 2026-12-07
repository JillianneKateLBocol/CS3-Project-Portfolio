# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

|     Class     | What does it represent? | Why is it needed? |
|---------------|-------------------------|-------------------|
|     Dormer    | A person, who is a      | For the dormer to |
|               | dormitory resident,     | make his/her      |
|               | that orders from the    | order and the     |
|               | menu, pays for it       | program can show  |
|               | digitally, and claims   | if it has been    |
|               | the order from the      | paid for and      |
|               | dorm lobby.             | store the order   |
|               |                         | in the program.   |
| Canteen Staff | The person, who works   | For the canteen   |
|               | within the canteen,     | staff to keep     |
|               | confirms the dormer's   | track of the      |
|               | order, prepares it, and | orders and to     |
|               | delivers it.            | update status of  |
|               |                         | the orders.       |
|     Order     | A list of foods and     | To organize the   |
|               | drinks that was         | orders made by    |
|               | selected by a dormer.   | the dormers and   |
|               |                         | keep track of     |
|               |                         | their status.     |
|   Menu Item   | The food and drink      | To keep track of  |
|               | options shown in the    | an item's         |
|               | menu.                   | availability.     |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
|   |   |
|   |   |
|   |   |

#### C. Overall Design Explanation

In the proposed system, a Dormer selects available Menu Items, places an order, and pays for it to generate an Order.Canteen Staff checks the stock of the Menu Items to confirm the order and updates the Order's status as it is prepared. Once the order is delivered to the dorm lobby, the Canteen Staff sends a notification so the Dormer can claim their Order.

