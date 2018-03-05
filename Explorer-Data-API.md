## API Documentation

This is the API that services the Aion Dashboard / Explorer with data

Please see the Dashboard System Architecture wiki page to see how this API fits into the broader dashboard architecture. 

This api services the SPA-based user interface of the dashboard. There are two distinct APIs:
1. **REST API**: to service query-able list and detail data
2. **Websocket** (STOMP over SockJS): to service real-time data streams 

**PLEASE NOTE**: This is not an officially supported API and is subject to change without notice, since it's sole purporse at this point is to service the official Aion dashboard with data; No guarantees or SLAs are provided on availability or accuracy of data serviced at the moment by the Aion Foundation. 

***

### REST Endpoints

**API Base**: `https://api.aion.network/aion`

<br/>

1. GET: Blocks list (all blocks, non-queryable)
```
/blocks?page=0&size=10&sort=blockNumber,desc
```
2. GET: Block details (queryable by hash or number)
```
/dashboard/findByBlockNumberOrBlockHash?searchParam=2e6641d22c2bdc0486f69ac07807bcb7058467943e58e28eddffa0bed9a08b4a
```
3. GET: Transactions list (all transactions, non-queryable)
```
/transactions?page=0&size=10&sort=blockNumber,desc
```
4. GET: Transaction detail (queryable by transaction hash)
```
/dashboard/findByTransactionHash?searchParam=480fba757d41ec5d279e48cb56c998eb583a02f0740e08da7a95bce61ac80eaf
```
5. GET: Transactions list (queryable by from OR to account address)
```
/transactions/search/findByFromAddrOrToAddr?fromAddr=8f30ce8eb81c57388bc25820b0f8d0612451c9f90091224028b9c562fc9c7036&toAddr=8f30ce8eb81c57388bc25820b0f8d0612451c9f90091224028b9c562fc9c7036&size=10&page=0&sort=timestampVal,desc
```
6. GET: Accounts list (all accounts, non-queryable)
```
/accounts?page=0&size=30&sort=balance,desc
```
7. GET: Account detail (queryable by account address)
```
/dashboard/findByAccountAddress?searchParam=8f30ce8eb81c57388bc25820b0f8d0612451c9f90091224028b9c562fc9c7036
```
8. GET: Top level search (query by: transaction hash, account address, block number or block hash)
```
/dashboard/search?searchParam=5000
```
9. GET: Dashboard realtime-data snapshot
```
/dashboard/view
```
10. GET: Block list (queryable by miner address)
```		
/blocks/search/findByMinerAddress?minerAddress=130ff536910afa1d59084c5f35043bf377f1208a4570542755f3ee22c4676f88&size=10&page=0&sort=blockNumber,desc
```
11. GET: Block and transaction details (queyable by block number OR block hash)
```	
/dashboard/getBlockAndTransactionDetailsFromBlockNumberOrBlockHash?searchParam=1059&transactionPageNumber=0&transactionPageSize=4&transactionSort=blockNumber,desc
```
12. GET: Block and transaction details (queryable by account address)
```
/dashboard/getBlockAndTransactionDetailsFromAccount?accountAddress=f7f1aa76f73c1d6a7d09c19c002b3e2acc8a81fe96d68afed0a37111a806c313&blockPageNumber=0&blockPageSize=10&transactionPageSize=10&transactionPageNumber=0&transactionSort=blockNumber,desc&blockSort=blockNumber,desc
```
13. Transactions list (queryable by block number OR block hash)
```
/dashboard/findTransactionByBlockNumberOrBlockHash?searchParam=1059&transactionPageNumber=0&transactionPageSize=4&transactionSort=blockNumber,desc
```

***

### Websocket (SockJS) Endpoints

See `/dashboard-api/examples` folder for connect, disconnect & subscribe examples

**SockJS Endpoint**: `https://api.aion.network/aion/dashboard-interface`

<br/>

1. SUBSCRIBE: Dashboard real-time data 
```
/dashboard/view
```