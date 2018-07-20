#  Fraud Detection Using Amazon Neptune

With Amazon Neptune, you can use relationships to process financial and purchase transactions in near real time to easily detect fraud patterns. Neptune provides a fully managed service to execute fast graph queries to detect that a potential purchaser is using the same email address and credit card as a known fraud case. If you are building a retail fraud detection application, Neptune can help you build graph queries to easily detect relationship patterns like multiple people associated with a personal email address, or multiple people sharing the same IP address but residing in different physical addresses.

Amazon Neptune Supports two widely used Open Standards for Graph Database; 
1. Property Graphs
2. RDF Graphs

For this demo we are going to use Property Graphs

## Steps:

1. Setup Amazon Neptune Cluster
2. Bulk Load data into Neptune
3. Query data using Apache TinkerPop Gremlin


## 1. Setup Amazon Neptune Cluster

We will setup Amazon Neptune cluster in US EAST REGION. Open the Neptune Quickstart link here: [https://docs.aws.amazon.com/neptune/latest/userguide/quickstart.html](https://docs.aws.amazon.com/neptune/latest/userguide/quickstart.html)

Select the cloud formation template for US EAST Region and Launch

## 2. Bulk Load data into Neptune

Neptune currently support connecting from EC2 instance inside VPC same as that of Neptune cluster. The cloudformation stack has created EC2 instance. 

Open terminal inside EC2 instance created and run following command in terminal

`curl -X POST `
    `-H 'Content-Type: application/json' `
    `http://<your-neptune-endpoint>:8182/loader -d '`
    `{ `
      `"source" : "s3://neptune101/", `
      `"accessKey" : "", `
      `"secretKey" : "",`
      `"format" : "csv", `
      `"region" : "us-east-1", `
      `"failOnError" : "FALSE"`
    `}'`

This loads three datasets into Neptune; 1. List of Persons 2. List of Merchants 3. Transactions done by Person at Merchants

You can view the sample datasets at: s3://neptune101

The load command returns a load identifier which can be used to query the status of load request

`curl -X GET 'http://<your-neptune-endpoint>:8182/loader/<load-id>?details=true&errors=true&page=1&errorsPerPage=3'
`

For more information about loading data into Amazon Neptune visit: [https://docs.aws.amazon.com/neptune/latest/userguide/bulk-load.html](https://docs.aws.amazon.com/neptune/latest/userguide/bulk-load.html)


## 3. Query data using Apache TinkerPop Gremlin

We are going to use Apache TinkerPop Gremlin to query data. 

refer this to setup Gremlin console and connect to your Neptune cluster

[https://docs.aws.amazon.com/neptune/latest/userguide/access-graph-gremlin-console.html](https://docs.aws.amazon.com/neptune/latest/userguide/access-graph-gremlin-console.html)

* List Persons

`g.V().hasLabel("Person")`

* List Merchants

`g.V().hasLabel("Merchant")`

* List Persons and merchants where they have done transactions

`g.V().hasLabel("Person").project("person","merchants").by("name").by(out().fold())`


* List Persons and merchants where they have done transactions (Disputed only)

`g.V().hasLabel("Person").project("person","merchants").by("name").by(outE().has("status","Disputed").inV().fold())`

* Find all Merchants where fraud Transactions were done, along with list of Victims

`g.V().hasLabel("Merchant").filter(__.inE().has("status","Disputed")).project("merchant","persons").by("name").by(inE().outV().fold())

==>[merchant:Apple_Store,persons:[v[Paul],v[Marc],v[Olivia],v[Madison]]]
==>[merchant:Urban_Outfitters,persons:[v[Paul],v[Marc],v[Olivia],v[Madison]]]
==>[merchant:RadioShack,persons:[v[Paul],v[Marc],v[Olivia],v[Madison]]]
==>[merchant:Macys,persons:[v[Paul],v[Marc],v[Olivia],v[Madison]]] '

* Identify point of origin of Fraud

`g.E().
  hasLabel('HAS_BOUGHT_AT').has('status', 'Disputed').as('disputed').
  outV().as('victim').
  outE('HAS_BOUGHT_AT').has('status', 'Undisputed').as('undisputed').
  filter(__.select('undisputed').where('undisputed', lt('disputed')).by('time')).dedup().             
  inV().as('store').
  group().by('name').by(__.select('victim').by('name').fold()).
  toList()`




