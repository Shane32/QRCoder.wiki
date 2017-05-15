1. [Introduction to the "Payload Generator"](#1-introduction-to-the-payload-generator)   
2. [Overview of the different payload types](#2-overview-of-the-different-payload-types)   
3. [Usage of the payload generators](#3-usage-of-the-payload-generators)   
   3.1 [BezahlCode](#31-bezahlcode)   
   3.2 [Bitcoin Payment Address](#32-bitcoin-payment-address)   
   3.3 [Bookmark](#33-bookmark)   
   3.4 [Calendar events (iCal/vEvent)](#34-calendar-events-icalvevent)   
   3.5 [ContactData (MeCard/vCard)](#35-contactdata-mecardvcard)   
   3.6 [Geolocation](#36-geolocation)   
   3.7 [Girocode](#37-girocode)   
   3.8 [Mail](#38-mail)   
   3.9 [MMS](#39-mms)   
   3.10 [Monero address/payment](#310-monero-addresspayment)   
   3.11 [One-Time-Password](#311-one-time-password)   
   3.12 [Phonenumber](#312-phonenumber)   
   3.13 [Shadowsocks configuration](#313-shadowsocks-configuration)   
   3.14 [Skype call](#314-skype-call)   
   3.15 [SMS](#315-sms)   
   3.16 [SwissQrCode (ISO-20022)](#316-swissqrcode-iso-20022)   
   3.17 [URL](#317-url)   
   3.18 [WhatsAppMessage](#318-whatsappmessage)   
   3.19 [WiFi](#319-wifi)   
4. [Development of own payload types](#4-development-of-own-payload-types)


## 1. Introduction to the "Payload Generator"
The payload generator is on the things, which make the QRCoder unique. It's a class which helps to generate special payloads (the text encoded in QR codes) that will start different actions on the device which scans the QR code.

Indeed a QR code can only encode a string (of text), but if this string has a special format, most* QR code scanners will perform a predefined action.

To help you to create these special formatted payload strings, we implemented the payload generators. These are easy-to-use classes, which check your data for invalid inputs and automagically create the fitting payload strings for you.

**Info:** *Keep in mind, that all payload types stand and fall with the commitment between QR encoders and QR scanner apps. Special payload types aren't defined in the QR code standard (ISO/IEC 18004). Most of the QR code scanner apps are able to interpret the payload types described on this page. But in a real world application you should test your QR codes against the scanners your users will use.*

## 2. Overview of the different payload types
Right now there are 19 different payload generators. To get a quick overview, have a look at the following table.

| (Class-)Name | What does it do, when scanned? | Specification |
| --- | --- | --- |
|BezahlCode|Opens the banking app for bank transfers, debits and banker's order. It's common in German-speaking countries and competes with the more common GiroCode.|[Bezahlcode specification](http://www.bezahlcode.de/wp-content/uploads/BezahlCode_TechDok.pdf)|
|BitcoinAddress|Starts Bitcoin app for transfers.|[BIP 0021](https://github.com/bitcoin/bips/blob/master/bip-0021.mediawiki)|
|Bookmark|Saves a bookmark to the default webbrowser.|[NTTdocomo MEBKM](https://translate.google.com/translate?sl=auto&tl=en&js=y&prev=_t&hl=de&ie=UTF-8&u=https%3A%2F%2Fwww.nttdocomo.co.jp%2Fservice%2Fdeveloper%2Fmake%2Fcontent%2Fbarcode%2Ffunction%2Fapplication%2Fbookmark%2F&edit-text=)|
|CalendarEvent|Adds an event to the user's calendar. Supports iCal and vEvent format.|[RFC 5545](https://tools.ietf.org/html/rfc5545)|
|ContactData|Adds a contact to the user's address book. Supports MeCard, vCard 2.1, vCard 3.0 and vCard 4.0 format.|[NTTdocomo MeCard](https://web.archive.org/web/20160304025131/https://www.nttdocomo.co.jp/english/service/developer/make/content/barcode/function/application/addressbook/index.html), [RFC 2425 (vCard 2.1)](https://tools.ietf.org/html/rfc2425), [RFC 2426 (vCard 3.0)](https://tools.ietf.org/html/rfc2426), [RFC 6350 (vCard 4.0)](https://tools.ietf.org/html/rfc6350)|
|Geolocation|Opens the maps app and shows the given location or opens Google Maps in browser.|[RFC 5870](https://tools.ietf.org/rfc/rfc5870)|
|Girocode|Opens the banking app for bank transfers. It's common in the European region and competes with the less common BezahlCode.|[EPC069-12](http://www.europeanpaymentscouncil.eu/index.cfm/knowledge-bank/epc-documents/quick-response-code-guidelines-to-enable-data-capture-for-the-initiation-of-a-sepa-credit-transfer/epc069-12-quick-response-code-guidelines-to-enable-data-capture-for-the-initiation-of-a-sepa-credit-transfer1/)|
|Mail|Opens the default email app and composes a new message. Supports *mailto:*, *MATMSG:* and *smtp:* format.|[RFCRFC 6068](https://tools.ietf.org/html/rfc6068), [NTTdocomo MATMSG](https://translate.google.com/translate?hl=de&sl=ja&tl=en&u=https%3A%2F%2Fwww.nttdocomo.co.jp%2Fservice%2Fdeveloper%2Fmake%2Fcontent%2Fbarcode%2Ffunction%2Fapplication%2Fmail%2F), [smtp URI scheme](https://www.iana.org/assignments/uri-schemes/prov/smtp)|
|MMS|Opens the standard messaging app and composes a new MMS. Either in *mmsto:* or in *mms:* format.|[RFC draft (mmsto)](https://tools.ietf.org/html/draft-wugofski-mms-uri-scheme-00), [Data Services: Whitepaper (mms)](https://ns-cdn.neustar.biz/creative_services/biz/neustar/www/resources/whitepapers/data-services/npac-uri-format-whitepaper.pdf)|
|MoneroTransaction|Opens the Monero wallet with transaction details.|[Monero URI scheme](https://github.com/monero-project/monero/wiki/URI-Formatting)|
|OneTimePassword|Encoded secret keys. May be used in combination with Google Authenticator for example.|[Key URI Format](https://github.com/google/google-authenticator/wiki/Key-Uri-Format)|
|PhoneNumber|Opens the phone's dialer app with given number.|[RFC 3966](https://tools.ietf.org/html/rfc3966)|
|ShadowSocksConfig|Opens ShadowSocks app with given configuration.|[ShadowSocks URI scheme](https://github.com/shadowsocks/shadowsocks/wiki/Generate-QR-Code-for-Android-or-iOS-Clients)|
|SkypeCall|Opens Skype app and calls given contact.|[Skype URI API reference](https://msdn.microsoft.com/en-us/library/office/dn745882.aspx)|
|SMS|Open SMS app and composes new message. Supports *sms:*, *sms:* (for iOS) and *SMSTO:* format.|[RFC 5724 (sms)](https://tools.ietf.org/html/rfc5724), [sms URI for iOS](http://stackoverflow.com/a/39572784/251719), [SMSTO (not common)](https://books.google.de/books?id=znquwoVIPGwC&pg=PA319&lpg=PA319&dq=%22smsto%22+specification&source=bl&ots=y3M-NvOaY8&sig=9VmWcLLa1nhYh84PNfwL9-TIegY&hl=en&sa=X&ved=0ahUKEwjvxsfft_LTAhVDnRoKHeMBCUMQ6AEIWzAI#v=onepage&q=%22smsto%22%20specification&f=false)|
|SwissQrCode|Opens a banking app for bank transfer or donations. Mostly common in Switzerland. Will be part of the new "QR-Rechnung" (former Einzahlungsschein).|[ISO 20022](https://www.paymentstandards.ch/dam/downloads/ig-qr-bill-de.pdf)|
|Url|Opens the given URL in default webbrowser.|[RFC 3986](https://tools.ietf.org/html/rfc3986)|
|WhatsAppMessage|Open whatsapp, lets you choose a contact and composes a new message with given text.|[WhatsApp URL Scheme](https://www.whatsapp.com/faq/en/iphone/23559013)|
|WiFi|When scanned, the scanning device can login to the given WiFi without typing the credentials.|[Short description](https://www.reddit.com/r/InternetIsBeautiful/comments/33evqp/generate_a_qr_code_for_wifi_networks/cqkhhoa/)|


## 3. Usage of the payload generators
### 3.1 BezahlCode
### 3.2 Bitcoin Payment Address
### 3.3 Bookmark
### 3.4 Calendar events (iCal/vEvent)
### 3.5 ContactData (MeCard/vCard)
### 3.6 Geolocation
### 3.7 Girocode
### 3.8 Mail
### 3.9 MMS
### 3.10 Monero address/payment
### 3.11 One-Time-Password
### 3.12 Phonenumber
### 3.13 Shadowsocks configuration
### 3.14 Skype call
### 3.15 SMS
### 3.16 SwissQrCode (ISO-20022)
### 3.17 URL
### 3.18 WhatsAppMessage
### 3.19 WiFi

## 4. Development of own payload types