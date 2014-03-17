
## MilkCocoa

**parameters**

host, app id, callback

**examples**

    var milkcocoa = new MilkCocoa('https://mlkcca.com', 'app id', function() {
      
    })

### dataStore

**parameters**

path

**return**

DataStore

**example**

    var ds = milkcocoa.dataStore('messages');

### signUp

**parameters**

email, password, option, callback

**return**

none

### signIn

**parameters**

email, password, option, callback

**return**

none

### signOut

**parameters**

callback

**return**

none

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

### push

**parameters**

element, callback

**return**

none

### query

**parameters**

query

**return**

Query

### get

**parameters**

callback

**return**

none

### set

**parameters**

element, callback

**return**

none

### remove

**parameters**

callback

**return**

none

### send

**parameters**

element

**return**

none

### on

**parameters**

event, callback

**return**

none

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

### desort

### sort

**parameters**

sort key

**return**

Query

### limit

**parameters**

limit

**return**

Query

### skip

**parameters**

skip

**return**

Query

### done

**parameters**

callback

**return**

none


