# Providers
 In Reserve, providers are economy plugins. There are two types of providers in Reserve, which we will cover along with how they should be implemented to provide a consistent experience regardless of the economy plugin.

## Types

In Reserve, there are two types of economy providers. These are called lax and strict providers.

### What's the Difference?
  So what exactly is the difference between the two types of providers and how are we able to implement each one? These are questions that will be answered for each type below.

#### Lax

##### What is it?
 A **lax economy provider** is an economy provider that doesn't fully implement the Economy API interfaces. It essentially is more akin to a Vault implementation than a pure Reserve Implementation. However, the economy consumer doesn't see any difference on their end. This just affects what happens internally in Reserve.

##### How To Implement?
  In order to become a **lax economy provider** an economy plugin must implement the following interfaces:
* LaxAdapter

These use the following classes:
* BasicCurrency
* BasicAccount

This package allows the economy plugin to maintain their respective codebase without forcing our interface structure onto them. When registering a LaxAdapter, a plugin should instead register their implemented LaxAdapter class with the corresponding server software's service registry instead of the core EconomyAdapter class. This is outlined in the code section. Internally, Reserve validates that a LaxAdapter service has been registered and automatically hooks an implementation of the EconomyAdapter class to the corresponding software's service registry. This means that the economy consumer sees no difference in the usage of a lax adapter.

##### The Code

Insert the code here

#### Strict

##### What is it?
 A **strict economy provider** is an economy provider that fully implements the Economy API and the corresponding interface structure. This means that the economy plugin fully adheres to the interfaces provided by Reserve without deviating from them.

##### How To Implement?
  In order to become a **lax economy provider** an economy plugin must implement the following interfaces:
* EconomyAdapter
* GenericAccount
* UniqueAccount
* HoldingsActionResult
* HoldingsMoveActionResult
* Currency

This allows for a more straightforward API implementation without Reserve having to do any internal registry due to not fully adhereing to the Economy API.

##### The Code

Insert the code here