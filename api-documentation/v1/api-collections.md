# API Collections

The OpenAlgo API Collections are a comprehensive set of tools designed to streamline your journey into algorithmic trading. Hosted on [GitHub](https://github.com/marketcalls/openalgo/tree/main/collections), these collections offer an intuitive and ready-to-use interface to interact with OpenAlgo’s powerful capabilities, making it easier for developers, traders, and enthusiasts to integrate and automate trading strategies.

## Postman

Import both files:

* [Postman collection](https://github.com/marketcalls/openalgo/blob/main/collections/postman/openalgo.postman_collection.json): the requests
* [Postman environment](https://github.com/marketcalls/openalgo/blob/main/collections/postman/openalgo.postman_environment.json): your address and your API key

Every request address starts with `{{base}}`, and the collection does not define that variable itself. Select the `openalgo` environment and set its variables:

| Variable | Value |
|---|---|
| `base` | The address of your OpenAlgo with a slash at the end: `http://127.0.0.1:5000/`, or `https://yourdomain.com/` for your own domain |
| `apiKey` | Your OpenAlgo API key. The requests send it as `apikey` |

Without the environment `{{base}}` is empty and the requests fail.

## Bruno

* [Bruno collection folder](https://github.com/marketcalls/openalgo/tree/main/collections/openalgo): the full set, in `IN_stock` and `crypto`. Get a copy of the repository and open the folder `collections/openalgo` in Bruno
* [Bruno collection file](https://github.com/marketcalls/openalgo/blob/main/collections/openalgo_bruno.json): a shorter set in one file to import

The HTTP requests hold the address `http://127.0.0.1:5000` and an empty `apikey`. The WebSocket requests (`ws_...`) in the folder hold `ws://127.0.0.1:8765`, and only `ws_authenticate` takes the key. If your OpenAlgo runs elsewhere, replace the address in the request: `https://yourdomain.com` for HTTP and `wss://yourdomain.com/ws` for WebSocket. Fill in your API key, and take it out again before you share a collection.
