|   |   |
|----------------------------|------------------------------------------------------|
| Module version             | 1.0.0 – as of 24.10.2025                             | 
| Module name:               | Kustom Checkout for the OXID eShop 7                 | 
| Module category:           | Payment methods / Payments                           |
| Module provider:           | Kustom AB – Brahegatan 10 – 114 37 Stockholm, Sweden | 
| Development of the module: | Fatchip GmbH (Mail: support@fatchip.de)              | 
| Kustom Merchant Support:   | support@kustom.co                                    | 

## 1. Feature Overview
### 1.1 Function description

This module enables you to extend your OXID eShop with the payment methods provided by Kustom. The “Kustom Checkout” integrates the payment options “Klarna invoice”, “Klarna instalment”, direct debit and credit card payments via Visa or MasterCard into a radically simple checkout solution. Your customers only need to provide information they already have in mind.
This greatly simplifies the purchase process and can cause your conversion rate to skyrocket—especially on smartphones and tablets. After installing this module and then activating the Kustom Checkout, your customers will have the option to switch directly from the product detail page or from the mini-basket to the Kustom Checkout. There, customers can complete the purchase simply by entering their email address and postal code.

### 1.2 System requirements and notes

For use of the OXID 7 Kustom Checkout module the following system prerequisites are required:

* Installed and operational OXID eShop version 7.0 or higher
* Kustom merchant account
* PHP version from 8.0 up to 8.4
* Shop must run with an SSL certificate and the https-address must be stored in the shop-config
* For automatic payment-status updates the shop must be externally reachable
* The server on which the OXID 7 Kustom Checkout module for the OXID eShop is to be used must naturally meet the OXID server and system requirements: https://docs.oxid-esales.com/eshop/de/7.1/installation/neu-installation/server-und-systemvoraussetzungen.html


### 1.3 External accessibility of the shop

Kustom sends requests to your OXID eShop for transaction validation. 


To allow such callback calls from Kustom to your shop, your shop must be freely reachable from the internet. This means it must not have password protection, IP blocking or firewall protection in your shop that prevents Kustom from sending the corresponding information to the shop. 


Pay particular attention if you want to test in your development or staging environment: HTTPS calls from the external Kustom servers to port 443 of your server must be allowed. 


## 2. Installation

To install the OXID 7 Kustom Checkout module carry out the following steps:

* Log in to the command line (CLI) and navigate to the root directory of the shop.
* Execute the following command:
   ```
   composer require fatchip-gmbh/kustom-checkout-oxid7
   ```
* Then activate the module via Extensions → Modules → “Kustom Checkout” → Base and click “Activate”. 


## 3. Update

The current version number of the OXID 7 Kustom Checkout module can be found under the project’s GitHub releases:  https://github.com/FATCHIP-GmbH/kustom-checkout-oxid7/releases

You can also follow our LinkedIn account for plugin-updates: https://de.linkedin.com/company/fatchip


To update the Kustom Checkout module for OXID 7 perform the following steps:

* Log in via sFTP/FTP to your server and switch to the root directory of the shop. 
* Open the composer.json and change the specified version to the version to which you want to update. 

* Log in to the command line (CLI) and navigate to the root directory of the shop. 
* Execute:
   ```
   composer update
   ```
* Log into the Admin of your OXID eShop. 
* Call up the plugin under Extensions → Modules. 
* Deactivate the plugin and activate it again. 

## 4. Configuration
### 4.1 Kustom menu

In the eShop Admin main menu a new section “Kustom” appears on the left with several submenu entries. 


### 4.2 General

For a detailed description of the various settings please refer to the tooltips [?] in the backend. 

|   |   |
|---|---|
| Mode: | Choose between Playground (test operation) and Live (productive operation). Switch to productive only after successful integration tests and consultation with your Kustom Integration Manager. | 
| Merchant ID / API username: | Enter your Kustom Merchant ID here. You received this in the welcome email from Kustom. This Merchant ID and the password apply globally for all countries unless you have received different Merchant IDs for individual countries, in which case you can add country-specific credentials below. | 
| Password / API password: | Enter the password appropriate for the Merchant ID. You received this in the welcome email from Kustom. | 
| Add country specific credentials (optional): | If you have received separate credentials from Kustom for individual countries:| 
| country | Select the country for which you want to add credentials. | 
| Merchant ID / API username: | Enter the Merchant ID/API username for this country. |
| Password / API password: | Enter the corresponding password/API password for this country. |
| Enable logging: | Enable the logging function so that all API communication with Kustom is recorded in the MySQL table tcKustom_logs. This can be useful for analysis or error-fixing. In productive operation it should be switched off, because large log volumes may accumulate and sensitive data might be stored. | 
| Send additional product data to Kustom?| |
| Product URLs: | Send the URLs of the article detail pages of the products in your customers’ shopping baskets to Kustom so that Kustom can link to your articles in the Kustom Portal. | 
| Image URLs: | Send the URLs of the article images of the products in your customers’ shopping baskets to Kustom so that Kustom can display them in the Kustom Portal. | 
| Enable anonymization: | Enable anonymization to hide the actual product names in the shopping basket from Kustom. This is recommended for online pharmacies for example, but should only be done after consultation with your Kustom Integration Manager. | 
| In language: | With this option you can deposit a suitable anonymized product title for each shop language.  |
| Anonymized product title: | Enter the string that will be sent to Kustom instead of the actual product title. Note: article numbers are also anonymized so no deduction to the purchased articles is possible.|  
| Allowed customer types | Here you can set whether the shop accepts only B2C transactions (default), only B2B transactions or both B2C and B2B, and which customer type is given priority. In certain target countries this causes the Kustom Checkout IFrame to immediately display an optimized form for companies vs. individuals. Please note that B2B functions are only activated on request for individual countries.  Contact your Kustom Account Manager if you wish to offer B2B sales so that this can be activated. 
| Kustom Checkout Delivery Method: | Selection of the shipping method which should be used for Kustom Express Checkout. |
| Set terms and conditions URI - mandatory: | Enter the URL to your GTC here. | 
| URL for Cancellation rights - mandatory: | Enter the URL to your website page with explanation of the right of withdrawal. | 
| URL for Shipping details - mandatory: | Enter the URL to your shipping details. | 