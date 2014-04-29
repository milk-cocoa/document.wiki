## MilkCocoa

**parameters**

host, app id, callback
```Javascript
    var milkcocoa = new MilkCocoa('https://mlkcca.com', 'app id', function() {
      /* on connected */
    });
```

### dataStore

**parameters**

path

**return**

DataStore

**example**

```Javascript
    var ds = milkcocoa.dataStore('messages');
```

***

### signUp

**parameters**

email, password, option, callback

**return**

none

***

### signIn

**parameters**

email, password, option, callback

**return**

none

***

### signOut

**parameters**

callback

**return**

none

***

### getCurrentUser

**parameters**

callback

**return**

none


***

## DataStore

### child

**parameters**

path

**return**

DataStore

**examples**
```Javascript
    var roomDataStore = milkcocoa.dataStore('room');
    var messageDataStore = ds.child('room id').child('messages');
```
***

### push

**parameters**

element, callback

**return**

none

**examples**
```Javascript
    ds.push({title : 'message title', content : 'message content'});
```
***

### query

**parameters**

query

**return**

Query

**examples**
```Javascript
    ds.query({}).done(function(datas) {
      for(var i=0;i < datas.length;i++) {
        console.log(datas[i]);
      }
    });
```
***

### get

**parameters**

callback

**return**

none

***

### set

**parameters**

element, callback

**return**

none

***

### remove

**parameters**

callback

**return**

none

***

### send

**parameters**

element

**return**

none

***

### on

**parameters**

event, callback

**return**

none

***

### off

**parameters**

event

**return**

none


***

## Query

### sort

**parameters**

sort key

**return**

Query

***

### desort

**parameters**

sort key

**return**

Query

***

### limit

**parameters**

limit

**return**

Query

***

### skip

**parameters**

skip

**return**

Query

***

### done

**parameters**

callback

**return**

none


