## Node - Express Server

#### App.js - Main Server file:
```javascript
var express = require('express');
var router = require('./servernode/router'); //Rutas de los servicios Express
var bodyParser = require('body-parser'); // Modulo de parseo de respuestas
var helmet = require('helmet'); //Modulo de seguridad
var app = express(); 
var port = (process.env.PORT || process.env.VCAP_APP_PORT || 8888);


app.use(express.static(__dirname + '/webapp'));
app.use(helmet());
app.disable('x-powered-by');
app.use( bodyParser.json() );  
app.use(bodyParser.urlencoded({     
  extended: true
}));

router.redirect(app);

app.listen(port);
console.log('NodeControlServer running at http://127.0.0.1:'+port+ ' pid:'+ process.pid+
		   ' running in : ' +  process.platform);
```

#### router.js - Express router files file:
```javascript
/*
 * Router 
 * */
var sp =  require('./bo/servers-persistence');
var task =  require('./bo/task-manager');
var console = require('./bo/server-console');

function route(app) {
	
	app.get('/', function(req, res) {
		res.sendFile(__dirname + '/index.html');
		res.end();
	});

	
	sp.startPaths(app);
	task.startPaths(app);
	console.startPaths(app);
}

exports.redirect = route;
```

#### File to define the services:
```javascript
function StartPaths(app){
	
	app.post('/servers/getAllServers', function(req, res) {getServers(req,res);});
	app.post('/servers/insertServer', function(req, res) {insertServer(req,res);});
	app.post('/servers/deleteServer', function(req, res) {deleteServer(req,res);});
	app.post('/servers/updateServer', function(req, res) {updateServer(req,res);});
}

function getServers(req, res) {
...
}
						
function insertServer(req, res) {
	...
}

function deleteServer(req, res) {
...
}

function updateServer(req, res) {
...
}

exports.startPaths = StartPaths;

```