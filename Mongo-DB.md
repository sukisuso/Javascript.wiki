## Mongo Plugin 

```javascript
var MongoClient = require('mongodb').MongoClient;
var dataBase= "mongodb://localhost/pdb";


//Find
var partidas = [];
	
	MongoClient.connect(dataBase, function(err, db) {
    		db.collection("partidas").find({partidaId:1},  function(err, docs) {
        			docs.each(function(err, doc) {
				            if(doc) {
				                partidas.push(partidaToAgenda(doc));
            				}else{
					                ... 
           							}
         						});
      					});
			});


MongoClient.connect(dataBase, function(err, db) {
    db.collection("agenda").insert(req.body.agenda,  function(err, docs) {
        res.send(true);
        res.end();
    });
	});

MongoClient.connect(dataBase, function(err, db) {
    		db.collection("agenda").remove({'_id':ObjectId(req.body._id)},  function(err, docs) {
        res.send(true);
        			res.end();
		    });
	});
```