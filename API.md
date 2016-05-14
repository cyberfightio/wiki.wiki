# CyberFight.API functions

## Standard methods: variable declarations, methods and loops.

### define(name, obj)

The API method is designed to add a field to the context. **Attention!** At the<br />
moment it is impossible to create fields with methods of the same name in the API<br />
context in the game. This will lead to their overwriting.<br />
* `name : string` - a name of the object;
* `obj : object` - an object added to the context.
* type of function : **synchronous**

```javascript
CyberFight.API
    .define("ten", 10);
    .method(function() {
        var getTen = this.ten;
    }
```

### intervalSet(name, time)

Allows you to create a timer and assigns a handler method to it. Every user is<br />
allowed to have not more than 5 intervals at the same time. All the subsequent<br />
methods in the chain will be executed within this interval.<br />
* `name : string` - a name of the timer;
* `time : number` - the timer interval in milliseconds.
* type of function : **asynchronous**

Example:<br />

```javascript
CyberFight.API
    .intervalSet("Tick", 1000)
    .method(function() {
        // ...your code...
    });
```

### intervalClear(name)

Clears the timer set earlier.<br />
* `name : string` - a name of the timer.
* type of function : **synchronous**

```javascript
CyberFight.API.intervalClear("Tick");
```

### loop(length, callback)

The method employs an asynchronous loop. The number of iterations does not<br />
exceed 1024, the timer between iterations is 1 ms. The methods can accept<br />
parameters. This model forbids putting one loop inside another loop.<br />
* `length : number` - number of iterations;
* `callback : function` - accepts `index`, is called by each iteration;
  * `index : number` - an index of the iteration.
* type of function : **asynchronous**

```javascript
CyberFight.API.loop(256, function(index) {});
```

### method(callback)

API method designed to add calls to the chain.<br />
* `callback : function` - a custom function;
* type of function : **synchronous**

```javascript
CyberFight.API.method(function() {});
```

## Methods of game interaction

### degrade(from, type)

Allows you to change type of the information object to one of the ancestors.<br />
* `from : number` - the position of the information object of the player that will be converted<br />
in the object ancestor;
* `type : string` - name of the information object - ancestor, see ObjectTree.
* type of function : **synchronous**

```javascript
var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);
CyberFight.API.degrade(target, "Cluster");
```

### invoke(from, method, params)

Allows the use of active methods of the information objects.<br />
* `from : number` - the position of the information object of the player, of which<br />
method is used;
* `method : string` - the string name of the method. The dot (a part of the active object<br />
name) is **obligatory**.
* `params : array` - parameters of the used method. They depend on the information<br />
object. For more examples, see ObjectTree.
* type of function : **asynchronous**

### move(from, to, count)

This method is used to move bytes. **Attention!** If you move all the bytes from a<br />
cell, the cell will collapse and become neutral with 0 bytes.<br />
* `from : number` - the position of the information object of the player, of which the<br />
bytes will be seized;
* `to : number` - the cluster where they will be placed;
* `count : number` - number of bytes to remove.
* type of function : **synchronous**

Example:<br />

```javascript
CyberFight.API.move(100, 101, 11);
```

### upgrade(from, type)

Allows the change of the type of the information object to one of the descendants.<br />
You can go from Cluster to Detector bypassing the factory, but in that case the sum<br />
of the full improvement will be considered as the final total.<br />
* `from : number` - the position of the information object of the player, which will be<br />
converted to the object-descendant;
* `type : string` - a name of the information object - descendant, see ObjectTree.
* type of function : **synchronous**

Example:<br />

```javascript
var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);
CyberFight.API.upgrade(target, "Factory");
```

## Helper methods

### clientidGet(callback)

The property which returns a client ID. In the object obtained with the help of<br />
snapshot() you will find the field named **clietid**. It contains a client ID or enemy<br />
ID, if the last one has been detected. If **clientid** equals **clientidGet()**, the cell<br />
belongs to the player. Neutral cells has **clientid** === 0.<br />
* `callback : function(clientid)` - method which uses **clientid**.
  * `clientid : number` - value **clientid**.
* type of function : **synchronous**

```javascript
CyberFight.API.clientidGet(function(el) { this.define("el", el); } );
```

### snapshot(callback)

Returns an object that contains the picture of the world.<br />
* `callback : function(snapshot)` - a method that uses the picture of the world.
  * `snapshot : array` - an array of values of the picture of the world.

Each element of the snapshot array contains the following fields :<br />
* `entityType : number` - returns the number that signifies the type of cluster :

  **1** - Cluster<br />
  **2** - Factory<br />
  **3** - Detector<br />
  **4** - Generator<br />
  **5** - Defender<br />
  **6** - Disabler<br />
  **7** - Improver<br />
  **8** - Shooter<br />
* `bytes : number` - number of bytes in the cluster;
* `entityid : number` - the memory address on the field : 1 - the first cell , 256 - the last one;
* `clientid : number` - contains ID of the client or the enemy, if the enemy has been detected.
* `handlers : array` - contains information about the methods.
  * `name : string` - a name of the method. The handlers array is associative, that’s why<br />
you get an access to it through the field name;
  * `type : number` - possesses values 0 and 1. 0 means passive ability and 1 means active one;
  * `current : number` - reflects the process of the ability execution, if it equals 0, then<br />
the ability can be used;
* `statuses : array` - contains number that indicates the availability status.

  **1** - Increased<br />
  **2** - Decreased<br />
  **3** - Protected<br />
  **4** - Disabled<br />
* type of function : **synchronous**

```javascript
CyberFight.API.snapshot(function(mas) {
        this.define("mas", mas);
    });
```

### storageGet(name, callback)

Function is used to get an object placed in the storage on the server.<br />
* `name : string` - a name of the object extracted from the storage.
* `callback : function(val)` - the method that uses the object from the storage.
  * `val` - an object from the storage.
* type of function : **synchronous**

Example:<br />

```javascript
CyberFight.API.storageGet("Message", function(message) {
        this.define("Message", message);
    });
```

### storageSet(name, obj)

The function is intended for placing the object in the repository on the server.<br />

* `name : string` - a name of the object.
* `obj : object` - an object placed on the server.
* type of function : **synchronous**

Example:<br />

```javascript
CyberFight.API.storageSet("Message", "Hello, world");
```

### outcome

This is a special object with the help of which on the client you can get the result<br />
of performing operations on the server. You can create an arbitrary field where you<br />
put information. You can get an access to it only from the console.<br />

```javascript
CyberFight.API.snapshot(function(snapshot) { outcome.snapshot = snapshot; } );
```