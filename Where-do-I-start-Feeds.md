## Introduction

CIF has the ability to generate Threat Intelligence "feeds" from its database of ingested and normalized threats. Minimum characteristics of a CIF feed are:

1. Filtered by indicator type (ipv4, fqdn, url, ipv6, email)
1. De-duplicated or aggregated by indicator
1. Whitelisting data-sets applied

With those minimum characteristics we would expect that people would apply additional filters, examples of these additional filters would be:

1. confidence (-c)
1. probability (--probability)
1. type (--tags botnet)
1. time period (--today, --last-day, --first_at YYYY-MM-DDT00:00:00Z)
1. format (-f csv, -f bind, -f snort)

## Examples

### FQDN

* indicator type: fqdn, Confidence: 4, Type (tags): phishing, Period: today, Output format: csv 

  ```
  cif --feed --itype fqdn -c 4 --tags phishing --today -f csv
  ```
* indicator type: fqdn, Confidence: 3, Type (tags): botnet, Period: today, Output format: bind

  ```
  cif --feed --itype fqdn -c 3 --tags botnet --today -f bind
  ```

### IPv4

* indicator type: ipv4, Confidence: 3, Output format: csv 

  ```
  cif --feed --itype ipv4 -c 3 --last-day -f csv
  ```
* indicator type: ipv4, Confidence: 3, Type (tags): exploit, Output format: csv

  ```
  cif --feed --itype ipv4 -c 3 --tags exploit --last-day -f csv
  ```

### URL

* indicator type: url, Confidence: 3, Type (tags): phishing, Period: last-day, Output format: json

  ```
  cif --feed --itype url -c 3 --tags phishing --last-day -f json
  ```
* indicator type: url, Confidence: 2, Type (tags): malware, Period: today, Output format: csv

  ```
  cif --feed --itype url -c 2 --tags malware --today -f csv
  ```

### Email

* indicator type: email, Confidence: 1, Type (tags): phishing, Period: last-day, Output format: csv
  
  ```
  cif --feed --itype email -c 1 --tags phishing --last-day -f csv
  ```

### IPv6

* indicator type: ipv6, Confidence: 1, Type (tags): scanner, Period: today, Output format: csv
  
  ```
  cif --feed --itype ipv6 -c 1 --tags scanner --today -f csv
  ```


