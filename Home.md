Welcome to the jams-and-jellies-service wiki!

# Desired demo flow:
1. Create a set of items for the store
2. View the items
3. Add item to order
4. View update order
4. Remove item from order
5. Check out
6. View finished order

# CRUD Structure:
## Tables
### Product
Fields: 
* Id (long)
* Name (string)

Get Mapping:
* /products - Returns all products
* /products/{id} - Returns product with the provided id

Post Mapping:
* /products - Create a new product

Put Mapping:
* /products/{id} - Overwrites product at provided id

Delete Mapping:
* /products/{id} - Deletes product at provided Id



### Order
Fields:
* Id (long)

Get Mapping:
* /orders - Returns all orders
* /orders/{id} - Returns order at provided id

Post Mapping:
* /orders - Creates new order

Delete Mapping:
* /orders/{id} - Deletes order at provided id



### OrderItem
Fields: 
* Id (long)
* PRODUCT_ID (product)
* ORDER_ID (order)
* count (long)

Get Mapping:
* /orderItems - Returns all order items
* /orderItems/{id} - Returns order items at provided id

Post Mapping:
* /orderItems - Creates new order item

Put Mapping:
* /orderItems/{id} - Overwrites order item at provided id

Delete Mapping:
* /orderItems/{id} - Deletes order item at provided id
