## Mongo Plugin 

```javascript
var MongoClient = require('mongodb').MongoClient;
var dataBase= "mongodb://localhost/pdb";


MongoClient.connect(dataBase, function(err, db) {
    db.collection("agenda").insert(req.body.agenda,  function(err, docs) {
        res.send(true);
        			res.end();
    });
	});
```