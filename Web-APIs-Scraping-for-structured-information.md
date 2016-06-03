# Current progress
* [Set of 30 feasible**ish** questions](https://docs.google.com/spreadsheets/d/1A2itCl8BJ_dc0Td3vzCVM_zmOb3b1K3NRqxiyPzaqi4/edit?usp=sharing) (can be written to)
* [stockq.py](https://drive.google.com/open?id=0Bw4-7XSfgRVAeHpwZUl6dHVqcVk) Script for parsing a JSON question and returning a decision + justification (for now just Stocks, above/below value on date decision) (needs finanget.py and testq.py (start with "python3 stockq.py testq.json"))
* [testq.json](https://drive.google.com/open?id=0Bw4-7XSfgRVAbVVPckVmalFYTGc) A single JSON question for testing.
* [finanget.py](https://drive.google.com/open?id=0Bw4-7XSfgRVAdHNuWXBCZjh6MVE) Script for fetching high-lo stock values.
* [commodity_json.py](https://drive.google.com/file/d/0B1Ak96bbKGwwcWVDNXR4d1pEUVU/view?usp=sharing) script for commodities values, input json, output json, in json as commodity can be par of Quandl code or just name of commodity. Should be treated on most of the inputs. Dependent on csv file attached below. 
* [commodities.csv](https://drive.google.com/file/d/0B1Ak96bbKGwwYzdLS1BxdGY2eW8/view?usp=sharing) file with list of all commodities which are accessible with Quandl


# The initial goal

> "yeah i think so.  The markets we'd want are anything on the NYSE,
> anything on NASDAQ, LSE, something like
> http://money.cnn.com/data/commodities/, or "pretty much anything on
> google finance."  As well as soccer, tennis, cricket, basketball,
> baseball, football, golf, boxing, nascar, horse racing results.
> Get the latest commodity trading prices for oil, gold, silver, copper
> and more on the U.S. commodities market and exchange at CNNMoney."

# As found by Silvester

>  - NYSE, NASDAQ, LSE
>          - ex.: Will google shares go over 750$ in 2015?
>          - finance.yahoo.com API: info at http://www.jarloo.com/yahoo_finance/
>                  - free
>                  - supports live prices, peaks, means, % change and more
>          - note: will be necessary to link companies with their stock symbols
>  - oil, gold, silver, copper
>          - ex.: Will price of gold decrease between Jan 1st and Jan 31st 2016?
>          - finance.yahoo.com

>  - sports
>          - multiple options listed here: http://riccomini.name/posts/game-time-baby/2012-09-29-streaming-live-sports-schedule-scores-stats-api/
>           - NFL, NHL, NBA, MLB, NASCAR, golf, soccer, horse racing, tennis, boxing and more can be scraped from http://www.nbcsports.com/
>          - ex.: Will Chelsea defeat Manchester United on Feb 7 2016?
>          - cricet: available from multiple apis, eg. http://www.cricapi.com/

## Cryptocurrencies

* LOT of Augur questions are this, and it seems like it should be very easy to do. [https://bitcoincharts.com/about/markets-api/](https://bitcoincharts.com/about/markets-api/), [https://bitcoinaverage.com/api](https://bitcoinaverage.com/api)
[http://coinmarketcap.com/](http://coinmarketcap.com/) seemingly very good and complete, no official API but there's for instance http://coinmarketcap-nexuist.rhcloud.com/ which apparently crawls it (and others)

### Průzkum

* Požadavky
  1. free zdroj
  2. historie vývoje měny
  3. více krypto-měn
  4. povolení alespon 1 požadavku za minutu (prozatím)
   + bonus by byl kdyby daná kryptoměna byla vyjádřena ve více papírových měnách

* https://bitcoincharts.com/about/markets-api/ - povolení volaní jednou za 15 min, json vrací pouze Bitcoin a ještě omezené pouze na 30 dní zpět, na delší data vrací CSV soubor, navíc používá ve volání symboly, které by se museli překládat, nevím zda by uživatelé pod nimi znali. 

* https://bitcoinaverage.com/api - pouze bitcoin, navíc JSON je opět jen pro CSV. Tedy jedině že by jsem si dané CSV stahoval a mazal, ale to by mohlo mít vliv už na rychlost skriptu.

* http://coinmarketcap.com/ nemá veřejné API

* http://coinmarketcap.northpole.ro/  - /all jsou jen dnes, /history prozatím jen měsíc zpět, ovšem hodlají ukládat a nechávat podle fora níže. Asi zatím nejlepší, více kryptoměn, free, nepíší omezení na query.
 
forum: https://www.reddit.com/r/CryptoCurrency/comments/4e5396/coinmarketcap_json_api/

* http://coinmarketcap-nexuist.rhcloud.com/  - pouze současný stav

* prošel sem dalších 4 API ale nikde nenašel zatím žádné co by splnovalo vše (BlockChain, CryptocChain, BlockTrail, Poloniex API (jen 24 hod. zpět))

## Finance info

* We can already fetch min-max history points of a given stock from http://ichart.finance.yahoo.com/
(script written by Milan). Which particular stock exchange(s) this history applies to is unclear, should be further examined. It does work for composite markers of the individual exchanges. Will need translation between company names and official abbreviations stock.

* http://finance.yahoo.com/ API should be able to provide data for any specified market (NASDAQ, LSE...), however, original URL provided in the [guide](https://greenido.wordpress.com/2009/12/22/yahoo-finance-hidden-api/) simply says the information has been moved to a different page, and the different page seems deaf to requests. Requires further research.

* Google finance API is [officially no longer available](https://developers.google.com/finance/). Needs investigation on possibilities of scraping or other options but is not very likely to be fruitful.

* Promising API for trade commodity value (gold, oil, copper) is [https://www.quandl.com/blog/api-for-commodity-data](https://www.quandl.com/). [Example.](https://www.quandl.com/api/v3/datasets/WORLDBANK/WLD_TEA_MOMBASA)

* quandl.com might seemingly be feasible for fetching [stock market data](https://www.quandl.com/blog/api-for-global-stock-data) as well. It seems almost too good to be true. Might be worth migrating the min-max script to if it proves reliable (or maybe to be used as cross reference). If the rest of finance.yahoo.com doesn't prove feasible, it might be a full replacement for that (fetching information for NASDAQ, LSE etc individually). 
 


## Sports results:

* soccer, tennis, cricket, basketball, baseball, football, golf, boxing, nascar, horse racing - all uncertain, see below.

Very few sources seem to have a broad scope, use of API or scraping might be necessary on per-sport basis. Considering how frequently do both APIs and layouts undergo changes, it might be infeasible to attempt maintaining information about so many at once.

* [https://www.stattleship.com/](https://www.stattleship.com/)
API, free for now. 
>>    NBA
>>    NFL
>>    NHL

* [Aggregate of sports related APIs ](https://market.mashape.com/explore?query=sports&page=1) which might be worth looking into further.

* Sent email to [http://www.optasports.com](http://www.optasports.com) which is an extensive sports data aggregator, waiting for reply. 

* Another interesting option worth exploring is the "fantasy sports" business, they keep vast amounts of real data as well and might be more willing to openly provide it. [https://developer.yahoo.com/fantasysports/](https://developer.yahoo.com/fantasysports/) seems like a possible good option

The search for source of sports results APIs makes it seem like a better approach than sports news APIs might be to gain info from betting brokers who hold vast and varied records of results from various sports.

* An attractive information source:
[http://www.oddsportal.com](http://www.oddsportal.com)
Vast amounts of information but no apparent open API available, scraping necessary?

## Weather
* Wolfram alpha api - is not suitable, problems :
 1. free only for non-commercial, experiments. Otherwise the customer has to pay.
 2. The output is xml, but there is no tag for  temperature. So the only way how to do it would be to parse the text in textplain tag
 3. weird behaviour, sometime I haven't got same results if I make same request again. 


### Infeasible options
* The often recommended **ESPN API** [closed down in 2014](http://espn.go.com/static/apis/devcenter/blog/read/publicretirement.html).
* State of [Yahoo fantasy sports API](https://developer.yahoo.com/fantasysports/) is highly questionable. Still available but seemingly unsupported for years. Queries to api and attempts to traverse the forum sometimes fail with system errors. (( The distinction between real and "fantasy" data feels dangerously ambiguous. ))
* Probably the [most recent thread](https://news.ycombinator.com/item?id=1791588) on the topic I ran into. It paints a very unpleasant picture when it comes to the possibilities of data gathering - the APIs are all excessively expensive and scraping is purposefully hampered by mixing in false data.