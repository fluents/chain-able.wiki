# typed
### simple

# type

<!--
### methods:
- validators
- typed
- prop
-->

<!-- - intro
- src
- tests
- example
- more -->

#### shorthand

```js
const chain = new TypeChain()
  .typed('short').type(val => typeof val === 'function')
chain.short(val => {})   // valid function
chain.short(!!Boolean)   // boolean, not a function, throws
```

<details>
<summary>
  <span><code>👀  <u><code>code</code>  <a href="#">🔗</a></u></code></span>
</summary>

```js
const chain = new TypeChain()
  .typed()
    .validators({string: val => typeof val === 'string'})
    .type('string')
    .name('eh')
    .onValid((val, chain) => chain.set('eh', val))
    .onInvalid((val, chain) => console.log('ignore it.'))
    .end()

chain.eh('valid string') // .onValid
chain.eh(Number)         // invalid, triggers .onInvalid
```
</details>

<!--
# agnostic
immutable
- src
- test
- example
- more
-->