![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/99087007-3035-4c01-8fdd-4345a60c4a53)

## Table of Contents

1. [What is GraphQL?](#what-is-graphql)
2. [HTTP and APIs](#http-and-apis)
3. [How does GraphQL work?](#how-does-graphql-work)
4. [GraphQL Queries](#graphql-queries)
    1. [Simple Example: Node Version](#simple-example-node-version)
5. [Example Queries](#example-queries)
    1. [Node Version](#node-version)
    2. [Chain Name](#chain-name)
    3. [Last Block](#last-block)
    4. [Node Health](#node-health)
    5. [Peers](#peers)
6. [Queries with Parameters](#queries-with-parameters)
    1. [Block Information by Height](#block-information-by-height)
    2. [Obtain the Asset Balance of an Address](#obtain-the-asset-balance-of-an-address)
7. [References](#references)

___________________________________________________________________________________________________

## What is GraphQL?
GraphQL is a query language for APIs and an execution environment for performing these queries against existing data. It allows clients to request exactly the data they need, improving efficiency and reducing the amount of data transferred compared to traditional REST APIs.

### HTTP and APIs
HTTP (Hypertext Transfer Protocol) is a set of rules for accessing resources on the web. These resources can be HTML files, data from a database, photos, text, etc. These resources are made available through an API (Application Programming Interface), which can be accessed via the HTTP protocol. This allows developers to request resources efficiently.

### How does GraphQL work?
GraphQL works by defining types and the properties available on those types (schema) and defining resolvers, which are functions responsible for obtaining the data for each field.  

Queries in GraphQL allow you to read data in a specific and efficient way. You can ask for exactly the data you need and get multiple resources in a single query.  

You can make enquiries by visiting the [Fuel RPC Endpoint](https://docs.fuel.network/docs/graphql/overview/#rpc-endpoint):  

https://testnet.fuel.network/v1/playground

You can use your own node in case you are running a Fuel node, +info:

https://github.com/Cumulo-pro/FuelTools/wiki/Running-a-Node-on-Fuel-Network

## GraphQL queries
A simple example, query the version of the node.  

```bash
query { nodeInfo{nodeVersion}}
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/82c6262e-96a6-43b6-a23f-f704eb0f45af)

If you are running a node you can run it in CLI:  
```bash
curl -X POST http://0.0.0.0:4000/v1/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{ nodeInfo{nodeVersion}}"}'
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/2c2dbcfb-cf18-4b37-9c16-fb9b7a09a6bd)

We can also copy the CLI code for use directly on your server using the COPY CURL button.  

![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/f9582171-6e91-425a-8694-c37a56e769e9)

```bash
curl 'https://devnet.fuel.network/v1/graphql' -H 'Accept-Encoding: gzip, deflate, br' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Connection: keep-alive' -H 'DNT: 1' -H 'Origin: https://devnet.fuel.network' --data-binary '{"query":"query { nodeInfo{nodeVersion}}","variables":{"height":"3412"}}' --compressed
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/d2f68a23-d2d8-44b6-b066-28c22bee5e1f)

## Example queries
### Node version
Returns the version of the node’s app  
```bash
query { nodeInfo{nodeVersion}}
```

### Chain Name
Returns the name of the Chain  
Returns the version of the node’s app  
```bash
query { chain{name}}
```

CLI
```bash
curl -X POST http://0.0.0.0:4000/v1/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{ chain{name}}"}'
```

### Last block
Returns the height of the last processed block.  
```bash
query { chain{latestBlock{ id height}}}
```

CLI
```bash
curl -X POST http://0.0.0.0:5000/v1/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{ chain { latestBlock { id height } } }"}'
```

### Node health
Indicates the status of the node
```bash
{"data":{"health":true}}
```

CLI
```bash
curl -X POST http://0.0.0.0:5000/v1/graphql \
-H "Content-Type: application/json" \
-d '{"query": "{ health }"}'
```

### Peers
Returns the peers of the node
```bash
query { nodeInfo{peers{id}}}
```

CLI
```bash
curl -X POST http://0.0.0.0:5000/v1/graphql \
-H "Content-Type: application/json" \
-d '{"query": "{ nodeInfo{peers{id}} }"}'
```

## Queries with parameters
The API has another type of queries that allow the introduction of parameters called query variables.  

### Block information by height
Displays the id of a block by entering its height.  
```bash
query Block($height: U64) { block(height: $height) { id } }
```

Variables:
```bash
{"height": "3412"}
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/d6e206cb-59a5-438d-8f3a-74803c230dd5)

### Obtain the asset balance of an address
Displays the balance of cryptographic assets associated with a wallet by entering its address.  
```bash
query Balance($address: Address, $assetId: AssetId) {
    balance(owner: $address, assetId: $assetId) {
      owner
      amount
      assetId
    }
  }
```

Variables:
```bash
{
  "address": "0xf4191cdce0e418264a745b4c1011dfa708a1da9face011aac8703537ce83a18a",
  "assetId": "0xf8f8b6283d7fa5b672b530cbb84fcccb4ff8dc40f8176ef4544ddb1f1952ad07"
}
```

![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/298f5995-86d6-4a42-84ae-2600b20f001b)

_______________________________________________________
## References
[Introduction to the Fuel GraphQL API](https://docs.fuel.network/docs/graphql/overview/#introduction-to-the-fuel-graphql-api)

[Recipes](https://docs.fuel.network/docs/graphql/recipes/#recipes)

