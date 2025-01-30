## Definitions
1. `Aggregation`: Collection and summary of data

2. `Stage`: One of the built-in methods that can be completed on the data, but does not permanently alter it

3. `Aggregation pipeline`: A series of stages completed on the data in order

Structure of an Aggregation Pipeline
```javascript
db.collection.aggregate([
    {
        $stage1: {
            { expression1 },
            { expression2 }...
        },
        $stage2: {
            { expression1 }...
        }
    }
])
```

## Using $match and $group Stages in a MongoDB Aggregation Pipeline

### $match
The $match stage filters for documents that match specified conditions. Here's the code for $match:
```javascript
{
  $match: {
     "field_name": "value"
  }
}
```

### $group
The $group stage groups documents by a group key.
```javascript
{
  $group:
    {
      _id: <expression>, // Group key
      <field>: { <accumulator> : <expression> }
    }
 }
```

### $match and $group in an Aggregation Pipeline
The following aggregation pipeline finds the documents with a field named "state" that matches a value "CA" and then groups those documents by the group key "$city" and shows the total number of zip codes in the state of California.
```javascript
db.zips.aggregate([
{   
   $match: { 
      state: "CA"
    }
},
{
   $group: {
      _id: "$city",
      totalZips: { $count : { } }
   }
}
])
```