To build the scraper, we require:

[Reddit's app](https://www.reddit.com/prefs/apps)

We need to create a reddit application to serve as the authenticator. This is done via the PRAW package, which connects to the application you can create from the link above. The application is needed to serve as an authenticator to allow Reddit scraping; it is possible to do this via a different package like BeautifulSoup, but the PRAW package is heavily personalized to tackle reddit scraping.

To create the reddit app, click on the link above and click the create application option (note: this may require you to create a reddit account). Once you've created the application, the application will have several information that PRAW will require to create the scraper. 