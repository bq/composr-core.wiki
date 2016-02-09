## Phrases

Phrases are one of the CompoSR strongest capabilities, they are JSON models that can define dinamic and customizable endpoints.
Each phrase is responsible of defining:
- One API endpoint
- The methods it responds to (POST, PUT, GET, DELETE)
- The code for each method
- The documentation for each request or response

Phrase Models can be considered just a way of representing the code CompoSR it's going to execute. 

For the end user, Phrase models may be something that they know nothing about, because the tools for developing phrases will abstract them from the model.

See the following Phrase model, it has an url `user/:userID` and stores a code for the `get` verb. See [composr-core](https://github.com/bq/composr-core) for more details on the phrases mechanisms.

```
{
    "url": "user/:userID",
    "get": {
        "code": "res.status(200).send({title: 'hello world', user: req.params.userID});",
        "doc": {
            "description": "Phrase description",
            "queryParameters": {
                "param1": {
                    "type": "number",
                    "description": "Param description",
                    "default": 0
                }
            },
            "responses": {
                "200": {
                    "body": {
                        "application/json": {
                            "schema": "{\n\t"$schema": "http://json-schema.org/schema",\n\t"type": "object",\n\t"description": "A canonical song",\n\t"properties": {\n\t\t"title": {\n\t\t\t"type": "String"\n\t\t},\n\t\t"artist": {\n\t\t\t"type": "String"\n\t\t}\n\t},\n\t"required": ["title", "artist"]\n}"
                        }
                    }
                }
            }
        }
    }
}
```

## How can I generate Phrase models ? 

> We are developing some cool tools that you will be able to use in order to avoid thinking about phrase models, and just worry about the code.
> **We will notify you when our *geeky* CLI is ready**


## Writting CompoSR phrases

On execution time all the phrases are wrapped inside this `Function` closure, meaning you can access any of it's params:

```
function phrase(req, res, next, corbelDriver, domain, config, metrics){
  //Your phrase code
}
```

- req, res, next : request parameters
- [corbel](https://www.npmjs.com/package/corbel-js): Corbel JavaScript SDK with an extended `corbel.generateDriver` function that generates `corbelDriver` instances with the correct `urlBase`.
- corbelDriver : An instance of corbelDriver provided by corbel, instantiated with your `Authorization` header if provided
- require : A package and snippet requirer
- metrics : A utility for emiting events
- config : A object that contains configuration values


### Phrases routing

composr-core has a similar routing mechanism than expressJS. You can define optional and fixed parameters on the urls by following this conventions:

- `:param` : Mandatory parameter
- `:param?` : Optional parameter

Some examples

- `user/:userId`
- `user/status/:optionalParam?`
- `thing/one`

```json
{
    "url": "paramsExample/:pathparam",
    "get": {
        "code": "res.status(200).send('path param: ' + req.params.pathparam + ',  query param: ' + req.query.queryparam);"
    },
    "post": {
       /*...*/
    },
    "put": {
       /*...*/
    }
}
```

*Note that you can skip composr-core routing mechanism and execute phrases by id*

### Phrases examples:

#### `count` value in collections query

```json
{
    "url": "countExample",
    "get": {
        "code": /*...*/
    }
}
```

where `code` should be a string with, this [corbel-js](https://github.com/bq/corbel-js) code snippet:

```javascript
//Example endpoint code
corbelDriver.resources.collection('test:ComposrTest').get(undefined, {
    aggregation: {
        $count: '*'
    }
}).then(function(response) {
    res.status(200).send(response.data.count);
.catch(function(error) {
    res.status(500).send(error);
});
```

#### Login a client 

Phrase code : 

```javascript
var corbel = require('corbel-js');
var ComposrError = require('ComposrError');
var utils = require('composrUtils');

function validateParams(){
  return Promise.resolve()
    .then(function(){
      if (!req.body || !req.body.jwt) {
        throw new ComposrError('error:jwt:undefined', '', 401);
      }
    });
}

function loginClient(){
  var corbelDriver = corbel.generateDriver({
    iamToken: '',
    domain : domain
  });
  /*
   - Required claims:
   - iss: CLIENT_ID
   - aud: 'http://iam.bqws.io'
   - scope: 'scope1 scope2'
   - exp: epoch + 1h
   */
  return corbelDriver.iam.token().create({
    jwt: req.body.jwt
  });
}


validateParams()
  .then(loginClient)
  .then(function(response){
    res.status(200).send(response.data);
  })
  .catch(function(err){
    res.status(err.status).send(err);
  });
```


## Code snippets

Code snippets are a minor form of `phrases`, they are accesible through the `require` function on your phrases.

```javascript
var mySnippet = require('snippet-mySnippet');

//Do whatever you want with that snippet
```

Corbel `domains` can only access it's own snippets, the Snippet syntax is the following one:

```javascript
//Random thing
var myModel = function(options){
  this.options = options;
}

//Mandatory exports
exports(myModel);
```

Those snippets are also stored in Corbel as JSON models.

```json
{
  "id": "domain:myModelSnippet",
  "codehash": "BASE64CodeHash"
}
```
