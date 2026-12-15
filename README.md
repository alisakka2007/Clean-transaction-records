Just wrapped up a data cleaning and validation task on a retail sales dataset (525 raw records).

Here is Data quick breakdown of the workflow:
• Deduplication & Standardization: Removed 25 duplicate order IDs and standardized text casing and whitespace across categories and regions.
• Data Quarantine: Isolated 8 incomplete records missing unit prices into a dedicated Quarantine tab to prevent calculation errors.
• Data Type Fixes: Converted text-formatted numbers and string dates into proper numeric and ISO date formats, resulting in 492 clean records.
• Revenue & Profit Logic: Built dynamic Excel formulas to calculate Gross Revenue and Gross Profit while automatically zeroing out returned orders (returned = 1).
• Quality Assurance: Documented test cases (Normal input, Missing input, and Constraint violations) in a validation log to verify formula accuracy.
