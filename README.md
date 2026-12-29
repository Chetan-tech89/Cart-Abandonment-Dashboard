# Cart-Abandonment-Dashboard
Cart Abandonment Pattern Analysis

A two-page Power BI dashboard that measures how often shoppers add items to their cart without buying, and where this is concentrated.

Dashboard overview

Business problem

Many shoppers add products to their cart but do not purchase. The product team needs to know how big the loss is and which categories, brands and times of day to investigate first.

Dataset

E-commerce event data (2019-Nov.xlsx): 1,048,575 rows of view, cart and purchase events.

Column	Meaning
event_time	When the event happened (UTC)
event_type	view, cart or purchase
product_id, category_id	Product and category numbers
category_code, brand	Category and brand names
price	Product price
user_id, user_session	Shopper and visit identifiers

The data covers only 1 November 2019, 00:00 to 16:00 UTC, because the Excel export stops at the worksheet row limit. The data file is not included in this repository.

Tools
Power BI Desktop
Power Query (cleaning and transformation)
DAX (measures)
Data preparation
Converted event_time to Date/Time and set column data types
Trimmed text fields and filled missing brand and category values
Added date, hour and time-of-day columns
Key measure
dax
Abandoned Cart Sessions =
VAR CartSet =
    CALCULATETABLE(VALUES(Events[user_session]), Events[event_type] = "cart")
VAR PurchaseSet =
    CALCULATETABLE(VALUES(Events[user_session]), Events[event_type] = "purchase")
RETURN
    COUNTROWS(EXCEPT(CartSet, PurchaseSet))

A cart is treated as abandoned when a session has a cart event and no purchase event.

Dashboard
Overview: KPI cards, hourly trend, cart status, time of day, top customers, categories, brands and insights
Details: customer journey funnel, abandonment rate by category and a detail table
Filters: hour, category and brand
Results
Metric	Value
Total sessions	247,306
Cart sessions	9,936
Abandoned cart sessions	4,408
Cart abandonment rate	44.36%
Smartphones have the most abandoned carts (2,698)
Headphones have a higher abandonment rate (50.2%) than smartphones (40.3%)
Samsung (1,288) and Apple (1,168) lead abandoned carts by brand
Afternoon has the highest abandonment rate (48.2%); Morning has the most abandoned carts (2,207)
Recommendation

Check smartphone pricing, stock, product pages and checkout performance first, then test one change and compare the abandonment rate.

Limitations
Less than one full day of data
No device or checkout-step fields
The data does not show why shoppers left
Many sessions record a purchase without a cart event
