### give me all business names and ids a <user> rated with minumum of <stars>

db.review.aggregate([{$match: 
   {$and:[
      {"user_id":"nOTl4aPC4tKHK35T3bNauQ"},
      {"stars": {$gt: 4}}
   ]}
},
   {$lookup:{
      from:"business", 
      localField: "business_id", 
      foreignField: "business_id", 
      as: "business"}
   }, 
   {$addFields:
      {"business":"$business"}},
      {$project:{"business.name":1, "business.business_id":1}}
])