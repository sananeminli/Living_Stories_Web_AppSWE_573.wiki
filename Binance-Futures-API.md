# Binance API for Kline/Candlestick Data
This wiki page provides code samples and documentation for using the Binance API to retrieve Kline/Candlestick data.

## Introduction
The Binance API allows you to programmatically access trading data from the Binance cryptocurrency exchange. This wiki page focuses on retrieving Kline/Candlestick data, which is used to represent price movements of a particular asset over a given time period.

## Getting Started
To use the Binance API, you don't need a Binance account. 

Retrieving Kline/Candlestick Data
To retrieve Kline/Candlestick data using the Binance API, you'll need to send an HTTP request to the Binance API server. Here's an example request URL for retrieving Kline/Candlestick data for the BTC/USDT trading pair with a 1-minute interval:

https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1m

This request URL includes the following parameters:

* `symbol`: The trading pair you want to retrieve data for (e.g. BTCUSDT).
* `interval`: The interval of the Kline/Candlestick data (e.g. 1m for 1 minute).
You can customize this request URL to retrieve Kline/Candlestick data for different trading pairs and intervals. The Binance API documentation provides a [list of valid symbols and intervals](https://binance-docs.github.io/apidocs/spot/en/#change-log), as well as additional parameters you can use to customize your request.

Here's an example Python script that uses the requests library to send a request to the Binance API and print out the Kline/Candlestick data:

<!-- insert image to here -->
![code](https://user-images.githubusercontent.com/57816597/221837768-7179d823-fa7c-45ee-b63c-99b336522b53.png)


This script sends a request to the Binance API and retrieves Kline/Candlestick data for the BTC/USDT trading pair with a 1-minute interval. It then prints out each Kline/Candlestick object in the response.
<!-- insert response here-->
![image](https://user-images.githubusercontent.com/57816597/221838341-5763a5f5-a4a1-4367-9877-f92fef89008c.png)



## Conclusion 
This wiki page provides informations for using the Binance API to retrieve Kline/Candlestick data. You can customize the request URL to retrieve data for different trading pairs and intervals, and use the response data in your own applications. The Binance API documentation provides additional information on how to use the API and its various endpoints.
