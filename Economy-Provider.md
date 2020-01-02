So you want to become an economy provider? The process is actually quite simple and requirements minimal steps. Unlike other APIs, Reserve economy providers are registered via a method in Reserve's main class, this allows server owners to change their provider later on with a simple command.

Step 1: The very first step is to implement the [Economy API](https://github.com/TheNewEconomy/Reserve/blob/master/src/net/tnemc/core/economy/EconomyAPI.java). Alternatively, Reserve also provides an optional [ExtendedEconomyAPI](https://github.com/TheNewEconomy/Reserve/blob/master/src/net/tnemc/core/economy/ExtendedEconomyAPI.java) which allows more detailed implementations, but will require you to implement [some interfaces](https://github.com/TheNewEconomy/Reserve/tree/master/src/net/tnemc/core/economy).

Step 2: The next step is to register your provider. Here's how we do that in The New Economy.  
`public void onEnable() {`  
  `if(getServer().getPluginManager().getPlugin("Reserve") != null) {`  
    `setupReserve();`  
  `}`  
`}`  

`private void setupReserve() {`  
  `//reserveEconomy is the name of the instance for TNE's EconomyAPI implementation.`  
  `Reserve.instance().registerProvider(reserveEconomy);`  
  `debug("Hooked into Reserve");`  
`}`  

Step 3: Add a soft depend to Reserve in your plugin.yml as such:  
`softdepend: [Reserve]`  

Step 4: Live happy knowing you have successfully become an economy provider for Reserve.