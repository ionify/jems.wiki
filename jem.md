## What's a jem?

A **jem** is any [module](http://tfd.com/module) of data or functionality [embedded](http://tfd.com/embedded) within an immediately-invoked [JSON](http://json.org/) structure. The word **jem**, **j**son–**e**mbedded **m**odule, is an [acronym](http://www.tfd.com/acronym) for that description.

## How does it look?

A **jem** looks like JSON [prefixed](http://www.tfd.com/prefixed) with a leading `+`, `~`, or `-` character. In its simplest form

```javascript
+{}, ~{}, -{}, +[], ~[], /* or */ -[]
```

In a more advanced form

```javascript
;
+
{ id: "Module",

  valueOf: 
    function activate () {
        // do something...
    }
}
;
```

## How does that work?

In [JavaScript](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-overview) environments, a **jem** is interpreted as a valid [Unary Expression](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-unary-operators). Its prefixed [+](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-unary-plus-operator), [~](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-bitwise-not-operator), or [-](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-unary-minus-operator) character is interpreted as a [unary operator](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-unary-operators) being applied to an [object](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-object-initializer)`{}` or [array](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-array-initializer)`[]` literal.

The `+`, `~`, and `-` unary operators each attempt to [convert](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-toprimitive) the object or array to a number. During that conversion the object or array's `valueOf()` method is called. [Overriding](https://en.wikipedia.org/wiki/Method_overriding) that method allows any code placed within it to be called when the module is evaluated.

## Where does it work?

**jems** are compatible with all [past](http://www.ecma-international.org/publications/standards/Ecma-262-arch.htm) and [present](http://www.ecma-international.org/publications/standards/Ecma-262.htm) versions of the [ECMAScript](http://en.wikipedia.org/wiki/ECMAScript) specification and all [JavaScript engines](http://en.wikipedia.org/wiki/JavaScript_engine) implementing those specifications.