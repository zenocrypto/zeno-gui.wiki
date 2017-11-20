### Failed to connect to PM2 daemon

The GUI requires an instance of [PM2](http://pm2.keymetrics.io/) running in the background. [PM2](http://pm2.keymetrics.io/) requires [NodeJS](http://nodejs.org). If you get this error, make sure you have both of them installed. 

Please follow the instructions on this wiki entry: "[Install PM2](https://github.com/zenocrypto/zeno-gui/wiki/Installation#2-install-pm2-required)".

### Server port **** already in use

This means that the server port you've configured is already in use by another process. Either stop this other process or change your port in the configuration file.

### Failed to validate licenses, please check your API keys

Your license could not be validated by the license server, please make sure you've entered your API key correctly. If you cannot solve the issue and are convinced this is wrong, please contact Sjakil.

### Could not find configuration file "./gui-config.json" (, it most likely contains invalid JSON)

There was a problem loading the configuration file. It is either missing or contains a character that interferes with the JSON structure. You can use [JSONLint](https://jsonlint.com/) to verify your JSON configuration.

### Couldn't find gunbot executable ("./gunthy-xxxxxx")

The GUI requires the Gunbot executables to be presented in your Gunbot directory. It does not work with the NodeJS (.js) version. You can configure the location of this executable in the GUI configuration.

### Couldn't load web server directory ("./gui")

This means the directory containing the web server files could not be located in your current working directory. Please make sure it is in place. You can always [download](https://github.com/zenocrypto/zeno-gui/releases) the files again.

### Error getting chart data / trade history / exchange balances (for kraken, poloniex, bittrex)

An error occured retrieving data from an exchange API. Most of the time these cannot be avoided. Keep an eye out for error number "403", this means something went wrong during authentication with the exchange, indicating there might be a problem with your key / secret. 

If you get a lot of 422 errors, please make sure that you are not using the same API key as for the Gunbot. It is usually best practice to use different API keys for each application. This is because they might otherwise interfere with eachother.