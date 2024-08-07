### Users Table
Description - Stores user-specific information.

Column | Type | Description
-- | -- | --
id | UUID | Primary Key
username | varchar | unique key
email | varchar | unique key
password | varchar | Super strong password
created_date | number | epoch timestamp in milliseconds
updated_date | number | epoch timestamp in milliseconds

### Categories Table

Column | Type | Description
-- | -- | --
id | UUID | Primary Key
user_id | UUID | Foriegn key to users (Optional for custom categories)
parent_id | UUID | Self-referencing foreign key (for sub-categories)
name | varchar | Name of the category or sub-category
description | TEXT | Description of the category (optional)
created_at | number | epoch in milliseconds
updated_at | number | epoch in milliseconds

### Accounts Table
Description - Stores information about different financial accounts.

Column | Type | Description
-- | -- | --
id | UUID | Primary Key
user_id | UUID | Foreign Key from Users table
account_name | varchar | Account name
account_type | varchar | Account type (cash/bank/investment/credit)
balance | decimal | Current balance
credit_limit | decimal | Maximum credit limit (if applicable)
current_balance | decimal | Current outstanding balance (if credit account)
min_payment_due | decimal | Minimum payment due (if credit account)
due_date | number | day of every month
created_date | number | epoch timestamp in milliseconds
updated_date | number | epoch timestamp in milliseconds

### Transactions Table
Description - Records all financial transactions.

Column | Type | Description
-- | -- | --
id | UUID | Primary key
user_id | UUID | Foreign key to Users
account_id | UUID | Foreign key to Accounts
transaction_type | varchar | Type of transaction (Income, Expense, Transfer, Loan/EMI, Credit Card Expense, Credit Card Repayment)
amount | decimal | Transaction amount
category | UUID | Foreign key to Categories
description | Text | Optional description
transaction_date | number | epoch in milliseconds
related_account_id | UUID | Related account for transfers or credit card (optional)
credit_card_expense | decimal | Amount of the expense if the transaction is a credit card expense (NULL otherwise)
credit_card_repayment | decimal | Amount of the repayment if the transaction is a credit card repayment (NULL otherwise)
created_at | number | epoch in milliseconds
updated_at | number | epoch in milliseconds

### Loans/EMI Table

Column | Type | Description
-- | -- | --
id | UUID| Primary key
user_id | UUID | Foreign key to Users
loan_type | varchar | Type of loan (Personal, Mortgage, Credit Card)
principal_amount | decimal | Original loan amount
interest_rate | decimal | Interest rate
total_amount | decimal | Total amount to be paid (including interest)
emi_amount | decimal | EMI amount per installment
total_emis | INT | Total number of EMIs
emis_paid | INT | Number of EMIs paid
next_due_date | number | epoch in milliseconds
status | varchar | Status of the loan (Active, Completed, Defaulted)
created_at | number | epoch in milliseconds
updated_at | number | epoch in milliseconds

