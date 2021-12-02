Welcome to the The-Grinch wiki!
Learn how to set up and utilize our project here.

### Installation

#### Python
[Python 3.9.7](https://www.python.org/downloads/release/python-397/) is the python version used to create this project, other versions can still run this code. 

*Python packages to install*
```python
       pip install tda-api
       pip install pymongo 3.12.0
       pip install cbpro
       pip install ta
       pip install bokeh
       pip install pandas
       pip install backtesting
       pip install matplotlib
       pip install plotly
       pip install praw
       pip install textblob
       pip install tweepy
       pip install fastquant
       pip install selenium
```

#### MongoDB

Install [Mongo DB Community Edition](https://www.mongodb.com/try/download/community?tck=docs_server&_ga=2.37157481.815051496.1638395478-1495730931.1634694199&_gac=1.187539034.1637259565.Cj0KCQiAkNiMBhCxARIsAIDDKNUgjYy3DzMu6SRgs8N3S6K1Ujmdj1Aph2cNJUpIYSJ7rNS2kEacpxwaAq6PEALw_wcB) as a service with default settings.
This will create a MongoDB instance on LocalHost. **It is easily viewed through MongoDB Compass, I recommend installing MongoDB compass as part of the MongoDB Community Edition when it prompts you.** Otherwise, MongoDB Shell can be downloaded and used to view the database.


#### API Tokens
The current version requires both TDA, Coinbase Pro, and Reddit tokens to run. With some edits that can be trimmed to make it function without one or the other.

**TDA**

[TD Ameritrade for Developers](https://developer.tdameritrade.com/)

**Coinbase Pro Sandbox**

Set up an account through [Coinbase Pro Sandbox](https://public.sandbox.pro.coinbase.com/)
After that, log in and navigate to your API settings [API](https://public.sandbox.pro.coinbase.com/profile/api)
Create a new API Key with at least view permissions.
Use the API Key to fill in the [SandboxKey.py](https://github.com/connorfewin/The-Grinch/blob/main/CBProScripts/SandboxKey.py) file settings

### Using The Grinch

1. Intialize the database by running app.py
    - It should pop up a small box like this: ![updateButton](https://student2.cs.appstate.edu/tripptd/Capstone/updateButton.png)
    - click that button to initialize the database with the price history of each stock in your TDA watchlist and any available pair from the CBPro 
account.

2. Now that the Database has relevant data, you can utilize scripts from [WebsiteVisual](https://github.com/connorfewin/The-Grinch/tree/main/WebsiteVisual) to view the same data displayed on our website. Make sure to switch the code near the end from making html figures to showing the plotly plots.
