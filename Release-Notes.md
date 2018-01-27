## v0.3.6
* access for pages to include Accounts User (and removed User which no longer exists in ERPNext)
* additional fixtures for simpler payments (supplier: IBAN, BIC, ESR PartNo; purchase invoice: payment type, ESR ref)
* ANSI-parsing for reading bank files

## v0.3.3
* changed Raiffeisen bank import algorithm (bugfix of #6), new pseudo-unique reference implemented. **Important: if you have previously imported records, the duplicate check does not work and will import payments again. Prevent by writing the new reference code (pseudo-unique) into the reference field of the old payment entries.**
* supports now Migrosbank for bank import
* character encoding issue resolved