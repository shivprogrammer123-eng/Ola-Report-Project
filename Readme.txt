Project Overview
Coffee Ride Analytics Analyzed 100,000+ rows of ride and sales data using Power BI and MySQL to build an operational dashboard and deliver actionable insights for product, pricing, and operations.
Dashboard / Slide Plan
Notes: build a 5‑slide presentation from the full dashboard; the dashboard contains the following visuals for deeper exploration.
    • Ride Volume Over Time — time‑series chart showing number of rides per day/week.
    • Booking Status Breakdown — pie/doughnut chart showing proportions of booking statuses (success, cancelled by customer, cancelled by driver, etc.).
    • Top 5 Vehicle Types by Ride Distance — bar chart ranking vehicle types by total distance covered.
    • Average Customer Ratings by Vehicle Type — column chart of average customer ratings per vehicle type.
    • Cancelled Rides Reasons — bar chart highlighting common cancellation reasons by customers and drivers.
    • Revenue by Payment Method — stacked bar chart of total revenue by payment method (Cash; UPI; Credit Card; etc.).
    • Top 5 Customers by Total Booking Value — leaderboard of customers with highest total spend.
    • Ride Distance Distribution Per Day — histogram or scatter plot showing ride distance distribution across dates.
    • Driver Rating Distribution — box plot visualizing spread of driver ratings by vehicle type.
    • Customer vs Driver Ratings — scatter plot comparing customer and driver ratings per completed ride to analyze correlation.
Key Deliverables
    • Interactive Power BI dashboard with filters for date range, vehicle type, location, and payment method.
    • 5‑slide executive deck summarizing top findings and recommended actions.
    • SQL snippets (see below) to reproduce key metrics and support dashboard queries.
    • Performance note: data processing and aggregations performed in MySQL; visual calculations and storytelling in Power BI.
Tech Stack
    • Data storage / querying: MySQL
    • Visualization / reporting: Power BI
    • Data volume: ~100,000 rows processed for dashboard calculations
SQL Questions
    1. Retrieve all successful bookings:
    2. Find the average ride distance for each vehicle type:
    3. Get the total number of cancelled rides by customers:
    4. List the top 5 customers who booked the highest number of rides:
    5. Get the number of rides cancelled by drivers due to personal and car-related issues:
    6. Find the maximum and minimum driver ratings for Prime Sedan bookings:
    7. Retrieve all rides where payment was made using UPI:
    8. Find the average customer rating per vehicle type:
    9. Calculate the total booking value of rides completed successfully:
    10. List all incomplete rides along with the reason:

