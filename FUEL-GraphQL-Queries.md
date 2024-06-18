![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/99087007-3035-4c01-8fdd-4345a60c4a53)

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



