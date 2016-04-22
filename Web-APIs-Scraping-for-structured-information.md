# The initial goal

> "yeah i think so.  The markets we'd want are anything on the NYSE,
> anything on NASDAQ, LSE, something like
> http://money.cnn.com/data/commodities/, or "pretty much anything on
> google finance."  As well as soccer, tennis, cricket, basketball,
> baseball, football, golf, boxing, nascar, horse racing results.
> Get the latest commodity trading prices for oil, gold, silver, copper
> and more on the U.S. commodities market and exchange at CNNMoney."

* soccer
* tennis
* cricket
* basketball
* baseball
* football
* golf
* boxing
* nascar
* horse racing

# Sports results:

* [https://www.stattleship.com/](https://www.stattleship.com/)
API, free for now. 
>>    NBA
>>    NFL
>>    NHL


* Sent email to [http://www.optasports.com](http://www.optasports.com) which is an extensive sports data aggregator, waiting for reply. 

* Another interesting option worth exploring is the "fantasy sports" business, they keep vast amounts of real data as well and might be more willing to openly provide it. [https://developer.yahoo.com/fantasysports/](https://developer.yahoo.com/fantasysports/) seems like a possible good option

The search for source of sports results APIs makes it seem like a better approach than sports news APIs might be to gain info from betting brokers who hold vast and varied records of results from various sports.

* Example of a very attractive information source:
[http://www.oddsportal.com](http://www.oddsportal.com)
No apparent open API available, scraping necessary?

As found by Silvester
 Structured Domains
==================

 - NYSE, NASDAQ, LSE
         - ex.: Will google shares go over 750$ in 2015?
         - finance.yahoo.com API: info at http://www.jarloo.com/yahoo_finance/
                 - free
                 - supports live prices, peaks, means, % change and more
         - note: will be necessary to link companies with their stock symbols
 - oil, gold, silver, copper
         - ex.: Will price of gold decrease between Jan 1st and Jan 31st 2016?
         - finance.yahoo.com

 - sports
         - multiple options listed here: http://riccomini.name/posts/game-time-baby/2012-09-29-streaming-live-sports-schedule-scores-stats-api/
          - NFL, NHL, NBA, MLB, NASCAR, golf, soccer, horse racing, tennis, boxing and more can be scraped from http://www.nbcsports.com/
         - ex.: Will Chelsea defeat Manchester United on Feb 7 2016?
         - cricet: available from multiple apis, eg. http://www.cricapi.com/

# Infeasible options
* The often recommended **ESPN API** [closed down in 2014](http://espn.go.com/static/apis/devcenter/blog/read/publicretirement.html).
* State of [Yahoo fantasy sports API](https://developer.yahoo.com/fantasysports/) is highly questionable. Still available but seemingly unsupported for years.
* Probably the [most recent thread](https://news.ycombinator.com/item?id=1791588) on the topic I ran into. It paints a very unpleasant picture when it comes to the possibilities of data gathering - the APIs are all excessively expensive and scraping is purposefully hampered by mixing in false data.