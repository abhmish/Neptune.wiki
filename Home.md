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

`g.V().hasLabel("Person").limit(5)`

==>v[John]
==>v[Zoey]
==>v[Ava]
==>v[Olivia]
==>v[Mia]

* List Merchants

`g.V().hasLabel("Merchant").limit(5)`

==>v[Justice]
==>v[Sears]
==>v[Sprint]
==>v[Abercrombie]
==>v[Wallmart]

* List Persons and merchants where they have done transactions

`g.V().hasLabel("Person").project("person","merchants").by("name").by(out().fold())`

==>[person:John,merchants:[v[Justice],v[Sprint],v[American_Apparel],v[Just_Brew_It],v[Soccer_for_the_City]]]
==>[person:Zoey,merchants:[v[Abercrombie],v[MacDonalds],v[Just_Brew_It],v[Subway],v[Amazon]]]
==>[person:Ava,merchants:[v[Sears],v[Wallmart],v[American_Apparel],v[American_Apparel],v[Just_Brew_It]]]
==>[person:Olivia,merchants:[v[Wallmart],v[Just_Brew_It],v[Soccer_for_the_City],v[Soccer_for_the_City],v[Apple_Store],v[Urban_Outfitters],v[RadioShack],v[Macys]]]
==>[person:Mia,merchants:[v[Sears],v[MacDonalds],v[Soccer_for_the_City],v[Soccer_for_the_City],v[Starbucks],v[Amazon]]]
==>[person:Madison,merchants:[v[Abercrombie],v[Wallmart],v[MacDonalds],v[Subway],v[Apple_Store],v[Urban_Outfitters],v[RadioShack],v[Amazon],v[Macys]]]
==>[person:Paul,merchants:[v[Sears],v[Wallmart],v[Just_Brew_It],v[Starbucks],v[Apple_Store],v[Urban_Outfitters],v[RadioShack],v[Macys]]]
==>[person:Jean,merchants:[v[Abercrombie],v[Wallmart],v[Soccer_for_the_City],v[Subway],v[Amazon]]]
==>[person:Dan,merchants:[v[MacDonalds],v[MacDonalds],v[Soccer_for_the_City],v[Amazon]]]
==>[person:Marc,merchants:[v[Sears],v[Wallmart],v[American_Apparel],v[Soccer_for_the_City],v[Apple_Store],v[Urban_Outfitters],v[RadioShack],v[Amazon],v[Macys]]]

* Find all Merchants where fraud Transactions were done, along with list of Victims

`g.V().hasLabel("Merchant").filter(__.inE().has("status","Disputed")).project("merchant","persons").by("name").by(inE().outV().fold())`

==>[merchant:Apple_Store,persons:[v[Paul],v[Marc],v[Olivia],v[Madison]]]
==>[merchant:Urban_Outfitters,persons:[v[Paul],v[Marc],v[Olivia],v[Madison]]]
==>[merchant:RadioShack,persons:[v[Paul],v[Marc],v[Olivia],v[Madison]]]
==>[merchant:Macys,persons:[v[Paul],v[Marc],v[Olivia],v[Madison]]] 

* Find all Undisputed transactions done prior to Disputed transactions

`g.E(). hasLabel('HAS_BOUGHT_AT').has('status', 'Disputed').as('disputed'). outV().as('victim'). outE('HAS_BOUGHT_AT').has('status', 'Undisputed').as('undisputed').filter(__.select('undisputed').where('undisputed', lt('disputed')).by('time')).as("t").inV().as("merchants").select("merchants","t","victim").
......1> select("victim","merchants", "undisputed").
......2> by('name').
......3> by('name').
......4> by(__.project('amount','time').by('amount').by('time')).dedup()`


==>[victim:Paul,merchants:Sears,undisputed:[amount:475,time:Fri Mar 28 00:00:00 UTC 2014]]
==>[victim:Paul,merchants:Wallmart,undisputed:[amount:654,time:Thu Mar 20 00:00:00 UTC 2014]]
==>[victim:Paul,merchants:Just_Brew_It,undisputed:[amount:986,time:Thu Apr 17 00:00:00 UTC 2014]]
==>[victim:Paul,merchants:Starbucks,undisputed:[amount:239,time:Thu May 15 00:00:00 UTC 2014]]
==>[victim:Madison,merchants:Abercrombie,undisputed:[amount:19,time:Tue Jul 29 00:00:00 UTC 2014]]
==>[victim:Madison,merchants:Wallmart,undisputed:[amount:91,time:Sun Jun 29 00:00:00 UTC 2014]]
==>[victim:Madison,merchants:MacDonalds,undisputed:[amount:630,time:Mon Oct 06 00:00:00 UTC 2014]]
==>[victim:Madison,merchants:Subway,undisputed:[amount:352,time:Tue Dec 16 00:00:00 UTC 2014]]
==>[victim:Madison,merchants:Amazon,undisputed:[amount:147,time:Sun Aug 03 00:00:00 UTC 2014]]
==>[victim:Olivia,merchants:Wallmart,undisputed:[amount:231,time:Sat Jul 12 00:00:00 UTC 2014]]
==>[victim:Olivia,merchants:Just_Brew_It,undisputed:[amount:742,time:Tue Aug 12 00:00:00 UTC 2014]]
==>[victim:Olivia,merchants:Soccer_for_the_City,undisputed:[amount:74,time:Thu Sep 04 00:00:00 UTC 2014]]
==>[victim:Olivia,merchants:Soccer_for_the_City,undisputed:[amount:924,time:Sat Oct 04 00:00:00 UTC 2014]]
==>[victim:Marc,merchants:Sears,undisputed:[amount:430,time:Sun Aug 10 00:00:00 UTC 2014]]
==>[victim:Marc,merchants:Wallmart,undisputed:[amount:964,time:Sat Mar 22 00:00:00 UTC 2014]]
==>[victim:Marc,merchants:American_Apparel,undisputed:[amount:336,time:Thu Apr 03 00:00:00 UTC 2014]]
==>[victim:Marc,merchants:Soccer_for_the_City,undisputed:[amount:11,time:Thu Sep 04 00:00:00 UTC 2014]]
==>[victim:Marc,merchants:Amazon,undisputed:[amount:134,time:Mon Apr 14 00:00:00 UTC 2014]]

* Identify point of origin of Fraud

`g.E(). hasLabel('HAS_BOUGHT_AT').has('status', 'Disputed').as('disputed'). outV().as('victim'). outE('HAS_BOUGHT_AT').has('status', 'Undisputed').as('undisputed').filter(__.select('undisputed').where('undisputed', lt('disputed')).by('time')).as("t").inV().as("merchants").select("merchants","t","victim").group().
by(__.select('merchants').coalesce(__.values('name'))).
by(__.fold().project('Suspicious_Store', 'Count', 'Victims').
by(__.unfold().select('merchants').coalesce(__.values('name'))).
by(__.unfold().select('t').dedup().count()).
by(__.unfold().select('victim').coalesce(__.values('name')).dedup().fold())).
unfold().select(values).dedup()`

==>[Suspicious_Store:Sears,Count:2,Victims:[Paul,Marc]]
==>[Suspicious_Store:Wallmart,Count:4,Victims:[Paul,Madison,Olivia,Marc]]
==>[Suspicious_Store:Abercrombie,Count:1,Victims:[Madison]]
==>[Suspicious_Store:MacDonalds,Count:1,Victims:[Madison]]
==>[Suspicious_Store:Soccer_for_the_City,Count:3,Victims:[Olivia,Marc]]
==>[Suspicious_Store:Just_Brew_It,Count:2,Victims:[Paul,Olivia]]
==>[Suspicious_Store:Amazon,Count:2,Victims:[Madison,Marc]]
==>[Suspicious_Store:Starbucks,Count:1,Victims:[Paul]]
==>[Suspicious_Store:Subway,Count:1,Victims:[Madison]]
==>[Suspicious_Store:American_Apparel,Count:1,Victims:[Marc]]



