# Data Dictionary

## sales_transactions_mock.csv
- transaction_id: Basket identifier for one purchase
- datetime: Transaction timestamp
- customer_id: Customer identifier
- store_id: Store identifier
- product_id: Product identifier
- product_name: Product name
- category: Product category
- qty: Quantity sold
- unit_price: Price per item
- promotion_id: Promotion identifier if applied
- net_sales: Sales value after discount

## product_master.csv
- product_id: Product identifier
- product_name: Product name
- category: Product category
- unit_price: Product price

## customer_master.csv
- customer_id: Customer identifier
- customer_segment: Customer segment for future personalization
- province: Customer province

## promotion_master.csv
- promotion_id: Promotion identifier
- promotion_name: Promotion description
- product_id: Product(s) included in promotion
- discount: Discount rate
- start_date: Promotion start date
- end_date: Promotion end date
