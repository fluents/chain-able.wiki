[getter]: https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/get
[setter]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/set

### ☮️ compatible
[getter][getter] [setter][setter]

```js
const Chain = require('chain-able')
```

```js
const chain = new Chain().extendGetSet(['ehOh'])

// can be used as normal object with getter/setters
chain.ehOh = false
const ehOh = chain.ehOh
ehOh == chain.ehOh == false

// when a value is passed in, it's a setter, same as using merge
chain.ehOh(true) === chain.setEhOh(true) === chain.merge({ehOh: true})

// when no value is passed in & it has no default,
// the result is the same as the getter
chain.ehOh() === chain.getEhOh() === true
```

### 🍭 decorations
```js
class Coolio extends Chain {
  constructor(parent) {
    super(parent)

    // decorates `ref` method with getter/setter,
    // with scoped reference to the method
    this.defineGetSet(['ref'])
  }
  ref(arg) {
    console.log(arg)
    return this.set('ref', ref)
  }
}

const coolio = new Coolio()
coolio.ref = 'eh' // logs eh
coolio.ref()      // === 'eh'
coolio.ref        // === 'eh'
coolio.ref('eh')  // logs eh
```
