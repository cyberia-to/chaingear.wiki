This block allow to keep information about public fundings (crowdsales, crowdfundings etc.)

Data structure of the crowdsales are following:
```
[crowdsales]
start_date = "dd/mm/yyyy" # type: date
end_date = "dd/mm/yyyy" # type: date
genesis_address = [btc = "btc_public_key"] # type: string
funding_tems = "funding_tems_url" # type: url
funding_url = "funding_url" # type: url
funding_operator = "null" # type: string
tokens_sold = amount of sold tokens # type: number
```