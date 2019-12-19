## REST API request specification

TopQ provides users with a complete set of API, can help users quickly access to the TopQ trading system, to achieve programmed trading.

#### 1.The root url:
* root url:https://www.topliq.com/

#### 2.The functionality REST API provides
* [The market](https://github.com/topq-exchange/api_docs_en/wiki/REST_api_reference#the-market)
* [Trade type information](https://github.com/topq-exchange/api_docs_en/wiki/REST_api_reference#trade-type-information)
* [Trading](https://github.com/topq-exchange/api_docs_en/wiki/REST_api_reference#account-information)
* [Account information](https://github.com/topq-exchange/api_docs_en/wiki/REST_api_reference#trading)
* [Deposit and withdrawal](https://github.com/topq-exchange/api_docs_en/wiki/REST_api_reference#deposit-and-withdrawal)

#### 3.Notes:

* Limited frequency rules
   * Public interfaces, such as the market quotation interface, are limited based on the requested IP
   * Private interfaces, such as trading interfaces, are restricted based on user ids
   * For specific interface frequency limit rules, refer to interface description
* All request parameters should be encapsulated according to the API instructions.
* Submit the encapsulated API request to the server by POST or GET.
* topliq.com processes the request and returns the appropriate JSON formatted result.
* Please request using HTTPS.
* Support all TopQ transactions on the site of the trading pair, on the new token to maintain synchronization with the site.

#### 4.Technical support:
* Technology discussion group: [telegram](https://www.topliq.com/static/img/telegram.860db94.png) (please specify uid and programming language when adding groups), we will try our best to help you answer questions.
