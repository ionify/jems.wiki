## What's a jem?

A **jem** is any [module](http://tfd.com/module) of data or functionality [embedded](http://tfd.com/embedded) within an immediately-invoked [JSON](http://json.org/) structure. The word **jem**, **j**son–**e**mbedded **m**odule, is an [acronym](http://www.tfd.com/acronym) of that description.

## How does it look?

A **jem** looks like JSON [prefixed](http://www.tfd.com/prefixed) with a leading `+`, `-`, or `~` character and can be as simple as

```javascript
+{}, -{}, ~{}, +[], -[], or ~[]
```

but may look more like

```javascript
;
+
{ message: "Hello World!",

  valueOf:
      function go () {
          console.log (this.message);    // Displays Hello World!
      }
}
;
```

## How does it work?

In [JavaScript](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-overview) environments, a **jem** is interpreted as a [unary expression](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-unary-operators) composed of a [+](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-unary-plus-operator), [-](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-unary-minus-operator), or [~](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-bitwise-not-operator) [unary operator](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-unary-operators) and an [object](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-object-initializer) or [array](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-array-initializer) literal [operand](http://www.tfd.com/operand).

When the unary expression is evaluated, the `+`, `-`, or `~` unary operator attempts to [convert](http://www.ecma-international.org/ecma-262/6.0/index.html#sec-toprimitive) the object or array to a number. During that conversion, the object or array's `valueOf()` method is called.

[Overriding](https://en.wikipedia.org/wiki/Method_overriding) the `valueOf()` method within a **jem** allows any code placed within that method to be called when the **jem** is evaluated as a unary expression.

## Where can I use it?

**jems** work everywhere JavaScript lives. They can be used in all [web browsers](https://en.wikipedia.org/wiki/Web_browser), web views, and [JavaScript runtimes](http://en.wikipedia.org/wiki/JavaScript_engine) that implement the [current ECMAScript Specification](http://www.ecma-international.org/publications/standards/Ecma-262.htm), or any of its [3rd](http://www.ecma-international.org/publications/files/ECMA-ST-ARCH/ECMA-262,%203rd%20edition,%20December%201999.pdf) or [later](http://www.ecma-international.org/publications/standards/Ecma-262-arch.htm) editions.