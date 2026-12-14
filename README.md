Customer Shopping Behavior Analysis

I used Python and Microsoft SQL Server to analyze 3,900 retail purchases. The project explores which products customers buy, how often they use discounts, and whether repeat buyers are more likely to subscribe.

Total revenue was $233,081, with an average purchase of $59.76. Among customers with more than five previous purchases, 27.6% subscribed, compared with 22.4% of customers with five or fewer. That 5.2 percentage point gap makes repeat buyers a promising audience for a subscription offer.

Dataset and workflow

The source dataset contains 3,900 rows and 18 columns covering customer demographics, purchase details, shipping, discounts, ratings, and purchase history.

Explore the data in Python. I loaded the CSV into pandas and checked data types, summary statistics, and missing values.

Clean and transform the data. I filled 37 missing review ratings with the median rating for each product category, standardized column names to snake case, and removed promo_code_used after confirming it duplicated discount_applied.

Create analytical features. I grouped ages into age_group and converted purchase frequency labels into purchase_frequency_days.

Load the data into SQL Server. I used SQLAlchemy and pyodbc to load the cleaned DataFrame into the customer table in the customer_behaviour database.

Analyze purchases with T-SQL. I ran ten queries in SQL Server Management Studio (SSMS) and documented the results in the project report.

SQL analysis

#

Business question

Result

1

How much revenue came from each gender?

Male customers accounted for $157,890 and female customers for $75,191.

2

How many discounted purchases exceeded the overall average purchase amount?

The query returned 839 purchases.

3

Which five products had the highest average ratings?

Gloves led at 3.9. Sandals, boots, hats, and skirts each showed 3.8.

4

How did spending compare across shipping methods?

The displayed averages were $60 for Express and $58 for Standard.

5

How much did subscribers and non-subscribers spend?

The 1,053 subscribers spent $62,645. The 2,847 non-subscribers spent $170,436.

6

Which products were most often bought at a discount?

Hats led at 50.00%, followed by sneakers (49.66%), coats (49.07%), sweaters (48.17%), and pants (47.37%).

7

How were customers distributed across loyalty segments?

3,116 loyal, 701 returning, and 83 new customers.

8

Which products led each category by order count?

Jewelry led Accessories (171). Blouses and pants tied in Clothing (171 each). Sandals led Footwear (160) and jackets led Outerwear (163).

9

How many repeat buyers subscribed?

Of 3,476 customers with more than five previous purchases, 958 subscribed and 2,518 did not.

10

Which age group generated the most revenue?

Young adults led with $62,143, followed by middle-aged adults ($59,197), adults ($55,978), and seniors ($55,763).

The subscription comparison uses the counts from queries 5 and 9. Among customers with five or fewer previous purchases, 95 of 424 subscribed. The observed difference does not establish whether subscribing causes customers to purchase more often.

Business recommendations

Test subscription offers with repeat buyers. Compare sign-up rates against a similar group that receives no offer.

Review hat discounts. Half of hat purchases used a discount. Compare sales volume and gross margin at different discount levels before expanding the promotion.

Test product placement. Feature gloves alongside category bestsellers and measure whether their high rating translates into more purchases.

Run the analysis locally

You’ll need Python, Jupyter, a running Microsoft SQL Server instance, SSMS, and Microsoft ODBC Driver 18 for SQL Server. If you use a different driver version, update the notebook connection settings to match.

Download or clone this repository and open its folder in a terminal.

Install the Python dependencies and launch Jupyter.

python -m pip install pandas sqlalchemy pyodbc jupyter
jupyter notebook

In SSMS, create the project database if it does not already exist.

IF DB_ID(N'customer_behaviour') IS NULL
    CREATE DATABASE customer_behaviour;
GO

Open the project notebook. Set the CSV path, SQL Server instance, and authentication settings for your environment. Keep credentials out of version control. Run the cells in order to clean and load the data.

Verify the load in SSMS before running the analysis script.

USE customer_behaviour;
GO

SELECT
    COUNT(*) AS purchase_count,
    SUM(purchase_amount) AS total_revenue,
    AVG(CAST(purchase_amount AS decimal(12, 2))) AS avg_purchase
FROM dbo.customer;

Expect 3,900 rows, $233,081 in revenue, and an average of $59.76 rounded to cents. Casting before averaging preserves fractional amounts when the source column holds integers.

Run the ten business queries in the SQL script and compare the results with the project report.

Author :

Syed Althaf

