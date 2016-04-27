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