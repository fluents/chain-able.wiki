### bindMethods(methods: Array<string>): Chain
simply iterates over methods and binds them to the instance

### chainWrap(methods: Array<string>): Chain
<details>
<summary><u>iterates over methods, wraps them so their value returns <code>Chain</code></u></summary>

```js
class Eh extends Chain {
  constructor(parent) {
    super(parent)
    this.chainWrap(['canada'])
  }
  canada(arg) {
    console.log(arg)
  }
}

const eh = new Eh()
eh.canada('log me') // this now returns Eh
```

</details>

#### setIfEmpty

<!-- php is_empty() -->

<details>
<summary>
  <span><code>👀  <u><code>title says it all</code>  <a href="#">🔗</a></u></code></span>
</summary>

```js
new Chain()
  .set('eh', true)
  .setIfEmpty('eh', false)    // eh is already set, ignored
  .setIfEmpty('canada', true) // canada is not set, so it .sets it

// same as doing this
// if (chain.has('eh') === false) chain.set('eh', false)
// or
// chain.when(!chain.has('eh'), c => c.set('eh', false))
```
</details>

### simple
#### tap
```js
chain
  .set('moose', {eh: true})
  .tap('moose', moose => {moose.eh = false; return moose})
  .get('moose') === {eh: false}
```

<!-- # feature-full -->
### dot-prop
<!-- - intro
- src
- tests
- example
- more -->


```js

class DotChain extends Chain {
  constructor(parent) {
    super(parent)
    this.nested = new Chain(this)
    this.nested.set('eh', true)
  }
  get(key) {
    const dotter = this.dotter()
      .name(key)
      .dotted((first, accessor, full) => {
        // console.log({first, accessor, full, val: super.get(full)})
        if (first === 'nested') return this.nested.get(accessor.join('.'))
        if (this.has(first)) return super.get(first)
        if (this.has(full)) return super.get(full)
        return super.get(full)
      })
      .otherwise(full => {
        // console.log('otherwise', {full})
        return super.get(full)
      })
      .value()

    return dotter
  }
}
const chain = new DotChain()
chain.get('nested.eh') === true

chain.set('moose.simple', 1).get('moose.simple') === 1

chain.set('canada', '🇨🇦').get('canada') === '🇨🇦'
chain.get('not-set') === undefined

```
