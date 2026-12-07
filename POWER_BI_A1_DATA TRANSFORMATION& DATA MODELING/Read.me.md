#### **📊 Power BI – Data Import \& Transformation Project**

#### 

##### **📌 Project Overview**



This project focuses on importing, cleaning, transforming, merging, and modeling sales data using Microsoft Power BI and Power Query Editor.



The objective is to prepare structured and accurate data for business analysis by applying various data transformation techniques and establishing relationships between multiple datasets.



##### **📂 Datasets Used**



This project uses three datasets:



###### **1. List of Orders**



Contains customer and order information.



Attributes:



* Order ID
* 
* Order Date
* 
* Customer Name
* 
* City
* 
* State
* 
* Category
* 
* Amount
* 
* Profit



###### **2. Order Details**



Contains detailed information about each order.



Attributes:



* Order ID
* 
* Category
* 
* Sub-Category
* 
* Quantity
* 
* Amount
* 
* Profit



###### **3. Sales Target**



Contains monthly sales target information.



Attributes:



* Category
* 
* Month of Order Date
* 
* Target





##### **🛠️ Tools \& Technologies**



* Microsoft Power BI
* 
* Power Query Editor
* 
* Data Cleaning
* 
* Data Transformation
* 
* Data Modeling
* 
* Data Aggregation



#### **🔄 Project Tasks \& Implementation**



##### **1. Data Import**



* Imported List of Orders.csv into Power BI.
* Opened the dataset using Transform Data.
* Imported Order Details.csv and Sales Target.csv into Power Query Editor.



##### **2. Row Limiting \& Data Types**



* Restricted the List of Orders table to the first 500 rows.
* Changed Order Date to Date data type.
* Converted Amount and Target columns into Fixed Decimal Number.



##### **3. Text Formatting**



* Applied Proper Case formatting to the Customer Name column to maintain consistent capitalization.



##### **4. Column Creation**



* Merged City and State columns to create a new column named Location.
* Created a custom column named Profit Margin.
* Profit Margin Formula: Profit Margin = (Profit / Amount) × 100



##### **5. Conditional Column**



Created a conditional column named Profit Status based on profit values:



* Profit < 0 Loss
* Profit = 0 Break-Even
* Profit > 0 Profit



##### **6. Merging Data (Joins)**



* Merged List of Orders and Order Details using Order ID.
* Named the merged output table as Orders Data.



##### **7. Handling Missing \& Duplicate Data**



* Identified missing values across all three tables.
* Applied suitable strategies:

&#x20;     Replacing missing values.

&#x20;     Removing unnecessary records.

&#x20;     Retaining null values with proper justification.



* Identified duplicate rows and applied appropriate handling strategies based on business logic.



##### **8. Sorting \& Filtering Data**



* Sorted Orders Data by Order Date in descending order.
* Applied filters to analyze orders from a specific state, such as Tamil Nadu.



##### **9. Grouping \& Aggregating Data**



Duplicated the Order Details table and performed the following operations:



* Count of Order ID.
* Average Profit by Category.
* Total Amount by Sub-Category.



Duplicated the Sales Target table and aggregated the total Target by Month of Order Date.



##### **10. Data Modeling**



Established relationships between the datasets:



* List of Orders and Order Details using Order ID.
* Order Details and Sales Target using Category.



Used Manage Relationships to ensure that relationships were active and correctly defined.



##### **🎯 Key Learning Outcomes**



Through this project, I gained practical knowledge of:



* Importing multiple datasets into Power BI.
* 
* Data cleaning and transformation using Power Query.
* 
* Changing data types and formatting text.
* 
* Creating custom and conditional columns.
* 
* Merging tables using joins.
* 
* Handling missing and duplicate values.
* 
* Sorting, filtering, grouping, and aggregating data.
* 
* Establishing relationships between multiple tables.
* 
* Understanding data modeling in Power BI.

