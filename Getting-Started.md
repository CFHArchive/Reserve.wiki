# Getting Started
In order to get started with Reserve, you must first identify if you are a provider or a consumer. A provider is an economy plugin itself, while a consumer is any plugin that simply needs access to an account or balance details, think of a shop plugin or land protection plugin(towny, factions, etc).

# Depending on Reserve

Now you must add Reserve as a dependency on your project, you may download the API jar from the [Releases Page](https://github.com/TheNewEconomy/Reserve/releases) and reference it using your IDE, or use a dependency manager such as Maven or Gradle. We recommend using Maven or Gradle. See the next section for details on maven and gradle.

## Maven


If order to include Reserve into your project via Maven use the following repository & dependency lines in your POM file.

```xml
<repositories>
    <repository>
        <id>reserve-repo</id>
        <url>https://repo.codemc.io/repository/maven-public/</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>net.tnemc</groupId>
        <artifactId>Reserve-API</artifactId>
        <version>1.0.0-SNAPSHOT-1</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```
## Gradle

In order to include Reserve into your Gradle project, first, add the Maven repository to your repositories section.

```gradle
repositories {
    // Reserve API
    maven {
        name = 'reserve-repo'
        url = 'https://repo.codemc.io/repository/maven-public/'
    }
}
```
Then you add the latest version into your dependencies category like so.

 ```gradle
 dependencies {
    // Reserve API
    compileOnly group:'net.tnemc', name: 'Reserve-API', version: '1.0.0-SNAPSHOT-1'
 }
```

# Implementing Reserve
Now that you've set up your project to work with Reserve, it's time to choose the APIs that you wish to implement.

* Economy
* Protection
* Permission