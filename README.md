# Online Grocery Delivery - Neo4j Project

Built a Zepto-like online grocery delivery platform using Neo4j for my college project assignment in semester 5.

# What I Built
- **Nodes**:
 -Customers
 -Products
 -Stores
 -Delivery Partners

 - **Relationships**:
  - Customers **PLACED** Orders
  - Orders **CONTAIN** Products
  - Products **AVAILABLE_AT** Stores
  - Orders **DELIVERED_BY** Delivery Partners
  - Orders **PAID_WITH** Payments
  - Customers **WROTE** Reviews related to Products and Delivery Partners
    
# Key Queries Implemented

- Retrieve all orders placed by a specific customer
- List products contained in a particular order
- Find customers who ordered from a specific store
- Identify top frequently ordered products platform-wide
- Suggest products frequently bought together
- Track pending orders and their assigned delivery partners
- Get reviews by a customer including the items and partners reviewed

  # Full Report
[Online Grocery Delivery Database](Online-grocery-delivery-database.pdf)

# What I Learned

- Designing a real-world supply chain using graph database principles
- Creating complex relationships and querying using Cypher
- Analyzing transaction and delivery data to generate business insights
- Leveraging Neo4j for recommendation and analytical features



