## Introduction

### Key Concern
DynamoDB is optimized for KNOWN ACCESS PATTERS.  There is a fair amount of up-front configuration of keys and indexes that is necessary, and that configuration needs to be undertaken with how you want to access the data in mind.

### Attributes
- Acid compliance
- Encryption at rest
- Point in time recorvery

### Billing
- On Demand: pay per/read and per/write
- Provisional: pay for a desired level of reads|writes/second and dynamo scales within your pricing agreement to meet that need

### Table records have fields that are identified as:
- Partition Key: Tells AWS where the data is on a physical storage node; sharding strategy uses this field as its hash input
- Sort Key / Range Key (optional): Tells AWS how to sort items that use the same attribute as partition key; used to store data close together and in sequential order for better performance
- Primary Key is Either
   - Partition Key Only: For tables that have no sort key
   - Composite Key: For tables that DO have a sort key, and the combination of primary key value and sort key value must be unique on the table.

## Service Technical Overview

### Secondary Index
- Local: 5/table, defined when the table is created. Basically just adds additional sort keys.  Can't be added later
- Global: 20/table, can have partition and sort keys different than the ones defined for the table.  Under the covers this just creates a whole new table that AWS keeps in synch for you.  Every global index, therefore increases cost and introduces the potential for latency.

### Terms
- RCU: Read capacity units
- WCU: Write capacity units