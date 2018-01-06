## Introduction
For tax purposes, the Swiss government publishes monthly exchange rates. These can be imported into ERPNext.

## Implementation
There is a script that automates the import of exchange rates. It can be execute from **bench** with

    $ bench execute erpnextswiss.scripts.swiss_exchange_rates.read_rates

Automate this with a cron job to execute on the first day of the month.