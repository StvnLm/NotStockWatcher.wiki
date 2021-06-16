### Design and Planning
* Draft up the UI for the web pages
* Draft database relationship diagram

### Senator App
User Story: As a user, I want to be able to view a senator's profile so I am able to see how they perform against the market.
* Task 1: Create a database model to store Senator information and Senator stock portfolio information
* Task 2: Create a python script to pull Senator information from Senator Stock Watch REST API
* Task 3: Store Senator information in database as its own table
* Task 4: Create a base HTML template (basic page /w minimal styling)
* Task 5: Create Senator HTML template (basic page w/ minimal styling)

### StockTicker App
User Story: As a user, I want to be able to view a portfolio of stock tickets, and compare them to the S&P 500 for the same time frame.
* Task 1: Create a database model to store stock information
* Task 2: Create a python script to pull Stock ticker information from Yahoo for a specific time frame
* Task 3: Create a python script to pull the moving averages of the SPY500
* Task 5: Create a python script to generate stock % return and net return for a portfolio of stocks
* Task 6: Create a basic HTML page for displaying stock performance (basic - minimal styling)

### Styling and integration
* Task 1: Develop the HTML/CSS styling for Senator webpage for better functionality and UI
* Task 2: Develop HTML/CSS styling for StockTicker webpage for better functionality and UI

### Testing Senator App
* Task 1: Create acceptance tests for Senator app, to ensure the Senator app is working as expected

### Testing StockTicker App
* Task 1: Create acceptance tests for StockTicker app, to ensure the StockTicker app is working as expected

### E2E testing
* Task 1: Test end-to-end functionality of the site w/ Selenium (?), to ensure the website is working end-to-end as a user

Testing notes:
* https://docs.djangoproject.com/en/3.2/topics/testing/tools/
* https://docs.djangoproject.com/en/3.2/topics/testing/overview/
* https://www.guru99.com/selenium-python.html#:~:text=Python%20language%20is%20used%20with,variation%20in%20their%20browser's%20design

### Deploy
Task 1: Deploy application into Heroku (or some other platform)