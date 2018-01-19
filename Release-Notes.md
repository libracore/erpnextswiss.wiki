## v0.3.3
* changed Raiffeisen bank import algorithm (bugfix of #6), new pseudo-unique reference implemented. **Important: if you have previously imported records, the duplicate check does not work and will import payments again. Prevent by writing the new reference code (pseudo-unique) into the reference field of the old payment entries.**
* supports now Migrosbank for bank import
* character encoding issue resolved