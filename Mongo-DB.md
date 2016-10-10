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

## Mongoose

```javascript

//Model Server
module.exports = function (mongoose) {
    
	var Schema = mongoose.Schema; 

	var Server = new Schema({
	    name: { type: String, required: true },
	    path: { type: String, required: true },
	    file: { type: String, required: true },
	    port: { type: Number, required: true }
	});

    return mongoose.model('Server', Server);
};

//Usage
var mongoose = require('mongoose');
mongoose.connect("mongodb://localhost/nodeservers");
var Server = require('../models/Server')(mongoose);
var ObjectId = mongoose.Types.ObjectId;

Server.find(function (err, docs) {
		    if (!err) {
			        res.setHeader('Content-Type', 'application/json');
		        	res.send(JSON.stringify(docs));
			        res.end();
		    } else {
			        res.status(500).send({ error: '[Error: Servers Mongo] Fallo recuperando datos.'});
			        res.end();
		    }
	});


var sv = new Server({
    		name: req.body.server_name,
    	path: req.body.server_path,
    	file: req.body.server_file,
    	port: req.body.server_port
	});
	
	sv.save(function (err) {
     		if (!err) {
         			res.send(true);
         			res.end();
     		} else {
			         res.status(500).send({ error: '[Error: Servers Mongo] No se ha podido insertar.'});
         			res.end();
     		}
	});


Server.findOneAndRemove({ _id: ObjectId(req.body._id) }, function(err) {
	     if (err) throw err;

	  	   res.send(true);
     res.end();
	});

Server.findOneAndUpdate({ _id: ObjectId(req.body._id) },
	 { 
	 	    name: req.body.server_name,
	 	    path: req.body.server_path,
	 	    file: req.body.server_file,
	 	    rt: req.body.server_port
	 }
	, function(err, user) {
	  if (err) throw err;
	  
  	res.send(true);
		  res.end();
	});
```