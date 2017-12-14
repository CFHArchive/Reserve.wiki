So you want to interact with the Economy API portion of Reserve... Well, you've come to the right place. It's actually quite simple, and may be done in three steps.

Step 1: Add a dependency to Reserve in your IDE, and in your plugin.yml, which may be done in two ways:

a) `depend: [Reserve] //This is if you absolutely have to have Reserve for your plugin to work`

b) `softdepend: [Reserve] //This is if you don't necessarily need Reserve for your plugin to work.`

Step 2: Call the API provider by the current Economy Provider:
`EconomyAPI api = Reserve.instance().economy().get();`

Now all you have to do is use the api variable to make your calls to the economy provider. If you would like to reference what may be called you may find the interface [here](https://github.com/TheNewEconomy/Reserve/blob/master/src/net/tnemc/core/economy/EconomyAPI.java).