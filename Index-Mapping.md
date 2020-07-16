Starting from StockD v4.2, support for renaming indices has been added. Following things are supported:  
- Automatically rename indices
- Keep only those indices present inside index map (Optional)
- Select indices from those present inside index map (Optional)


# What is this index map?  

Index Map (or Index Translation Table) is a mapping which tells StockD about how to rename indices. You can find the index map at the bottom of this page.
See [this issue](https://github.com/virresh/StockD/issues/3) for details on why this mapping is required.

### Implementation Details
Index Map is implemented as a JSON dictionary. The exact dictionary can be found at https://virresh.github.io/StockD/indexmap.json

# How does automatic renaming work?

For any index that is *not* in the index map, StockD will use automatic renaming in order to remove spaces.

Automatic renaming will
- Replace "Nifty" with "NSE"
- Remove spaces
- Convert to uppercase

So as an example, "Nifty CPSE" will be renamed as "NSECPSE".  

# Index Map

| Actual Index Name | Converted Name |
| ----------------- | -------------- |
| CNX NIFTY | NIFTY |
| NIFTY 50 | NIFTY |
| CNX NIFTY JUNIOR | JUNIOR |
| NIFTY NEXT 50 | JUNIOR |
| CNX BANK | BANKNIFTY |
| BANK NIFTY | BANKNIFTY |
| NIFTY BANK | BANKNIFTY |
| CNX 100 | NSE100 |
| NIFTY 100 | NSE100 |
| CNX MIDCAP | NSEMIDCAP |
| NIFTY MIDCAP 100 | NSEMIDCAP |
| CNX IT | NSEIT |
| NIFTY IT | NSEIT |
| CNX 500 | NSE500 |
| NIFTY 500 | NSE500 |
| CNX DEFTY | NSEDEFTY |
| NIFTY50 USD | NSEDEFTY |
| NIFTY MIDCAP 50 | MIDCAP50 |
| S&P ESG INDIA INDEX | NSEESG |
| CNX NIFTY SHARIAH | NSESHARIAH |
| NIFTY50 SHARIAH | NSESHARIAH |
| CNX 500 SHARIAH | SHARIAH500 |
| NIFTY500 SHARIAH | SHARIAH500 |
| CNX INFRA | NSEINFRA |
| NIFTY INFRA | NSEINFRA |
| CNX INFRASTRUCTURE | NSEINFRA |
| NIFTY INFRASTRUCTURE | NSEINFRA |
| CNX REALITY | NSEREALTY |
| NIFTY REALITY | NSEREALTY |
| CNX ENERGY | NSEENERGY |
| NIFTY ENERGY | NSEENERGY |
| CNX FMCG | NSEFMCG |
| NIFTY FMCG | NSEFMCG |
| CNX MNC | NSEMNC |
| NIFTY MNC | NSEMNC |
| CNX PHARMA | NSEPHARMA |
| NIFTY PHARMA | NSEPHARMA |
| CNX PSE | NSEPSE |
| NIFTY PSE | NSEPSE |
| CNX PSU BANK | NSEPSUBANK |
| NIFTY PSU BANK | NSEPSUBANK |
| CNX SERVICE | NSESERVICE |
| NIFTY SERV SECTOR | NSESERVICE |
| NIFTY SERVICES SECTOR | NSESERVICE |
| CNX AUTO | NSEAUTO |
| NIFTY AUTO | NSEAUTO |
| CNX FINANCE | NSEFINANCE |
| NIFTY FINANCE | NSEFINANCE |
| NIFTY FINANCIAL SERVICES | NSEFINANCE |
| CNX METAL | NSEMETAL |
| NIFTY METAL | NSEMETAL |
| INDIA VIX | VIX |
| LIX15 | NSE100LIQ15 |
| NIFTY100 LIQUID 15 | NSE100LIQ15 |
| CNX DIVIDEND OPPORTUNITIES | NSEDIVOPPS50 |
| NIFTY DIVIDEND OPPORTUNITIES 50 | NSEDIVOPPS50 |
| CNX MEDIA | NSEMEDIA |
| NIFTY MEDIA | NSEMEDIA |
| CNX COMMODITIES | NSECOMMODITIES |
| NIFTY COMMODITIES | NSECOMMODITIES |
| CNX CONSUMPTION | NSECONSUMPTION |
| NIFTY CONSUMPTION | NSECONSUMPTION |
| NIFTY 8-13 YR G-SEC | NSEGSEC10 |
| NIFTY 10 YR BENCHMARK G-SEC | NSEGSECBM |
| NIFTY 10 YR BENCHMARK G-SEC (CLEAN PRICE) | NSEGSECBMCLEAN |


