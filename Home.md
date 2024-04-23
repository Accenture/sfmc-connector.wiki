# Accenture Custom Connector for SFMC

Some templated code for anyone to integrate with SFMC using API. This attempts to demonstrate but not cover all use cases.
Feel free to request features/propose pull requests.

[This repository](https://github.com/Accenture/sfmc-connector/tree/main/src/org-dependent) contains some simple example implementations which could use this repository

# Setup Steps

NOTE: checkout [this repository](https://github.com/Accenture/sfmc-connector/tree/main/src/org-dependent) for examples of below which may speed up

- Create External Credential
  - Name = MKTCustomConnector
  - Type = Custom
  - Principle Name = 'MKTCustomConnector'
  - Authenticaiton Parameters "client_id" and "client_secret"
- Create Named Credential
  - Name = MKTCustomConnector
  - URL = Add auth url in format "https://TENANTID.auth.marketingcloudapis.com"
  - Generate Auth Header = false
  - Allow Formulas in HTTP Body = true
- Add External Credential to Permission Set
- Create Remote Site Settings for
  - REST - example https://TENANTID.rest.marketingcloudapis.com
  - SOAP - example https://TENANTID.soap.marketingcloudapis.com
