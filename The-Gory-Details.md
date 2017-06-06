![](https://upload.wikimedia.org/wikipedia/en/thumb/3/3a/LookAroundYou_Series1DVD.jpg/220px-LookAroundYou_Series1DVD.jpg)

Our task is to write a proxy that simulates an object while intercepting and squirreling away all writes to that object. The mention of intercepting immediately suggests that we should use a object proxy, and luckily for us those are part of ES6:

```javascript
const writeCache = {};
return new Proxy(object, {
    set(target, property, value, receiver) {
        writeCache[property] = value;
        return true;
    }
});
```
Since we don't actually set the property on the object in the call to `set()`, the object is never mutated. Of course, when we set a property on a real object, we get the new value back when we read the property later, so we need to add a `get()` that pulls from the cache if possible:

```javascript
return new Proxy(object, {
    get(target, property, receiver) {
        return writeCache[property] || target[property]
    },
    set ...
});
```

`ownKeys()`, `has()`, and `getOwnPropertyDescriptor()` are also necessary to get parity with regular objects, and all can be designed using a similar approach. So far, so good - at least for scalar properties. Nested objects give us some trouble, as using the current approach we can mutate a nested property on our proxy simply by doing

```javascript
myProxy.nestedProp.thing = 'something new'
``` 
In fact, because we haven't actually assigned to `myProxy.nestedProp`, our writeCache will be empty after the above operation, which violates our invariant. Clearly our nested object needs a proxy of its own. To accomplish this we can create a factory method and call that recursively, like so:

```javascript
function buildProxy(writeCache, object) {
    return new Proxy(object, {
        get(target, property, receiver) {
            if (property in writeCache) {
                return writeCache[property];
            } else if (typeof target[property] === 'object') {
                return buildProxy(writeCache, target[property]);
            } else {
                return target[property];
            }
        },
        set ...
    });
}
```
Two things to call out here - first, we pass the writeCache down via the recursive call, so all writes to every part of the object tree will be stored in the same data structure. Second, if the property is in `writeCache`, we 
return its value, even if it's a nested object. To see why this makes sense, imagine we did something like `myProxy.nestedProp = {somethingNew: "I'm new!"}`. Now `nestedProp` contains a new object - and since we just created that object, there's no way it can be a part of the original object tree.