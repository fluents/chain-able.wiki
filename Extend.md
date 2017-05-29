#### extend
- `.debug` is built into `ChainedMapExtendable` and all sub classes

```js
class Chain extends Chainable {
  constructor(parent) {
    super(parent)
    this.extend(['eh', 'canada'])
  }
}

// doing the above is the same as
class Chain extends Chainable {
  eh(arg) {
    return this.set('eh', arg)
  }
  canada(arg) {
    return this.set('canada', arg)
  }
}
```

#### extendAlias
```js
chain.extendAlias(['eh'], 'canada')
chain.eh == chain.canada
```

<!--
- extendPrefixed
- extendWith
- extendDefault
-->

#### extendFalse
```js
chain.extendTrue(['lies']).lies().get('lies') === false
```
#### extendTrue
```js
chain.extendTrue(['truth']).truth().get('truth') === true
```
#### extendIncrement
```js
chain.extendIncrement(['index']).index().index().index()
chain.get('index') === 3
```
