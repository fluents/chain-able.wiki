# simple snippet
For a minimal chaining setup with the bare bones features, this snippet is excellent.

If more features are needed, it's compatible to just swap out for chain-able.

```js
class Chain {
  constructor(parent) {
    this.parent = parent
    this.store = new Map()

    this.get = key => this.store.get(key)
    this.has = key => this.store.has(key)
    this.clear = () => {
      this.store.clear()
      return this
    }
    this.set = (key, val) => {
      this.store.set(key, val)
      return this
    }
    this.delete = key => {
      this.store.delete(key)
      return this
    }
    this.when = (truthy, t = Function.prototype, f = Function.prototype) => {
      if (condition) t(this)
      else f(this)
      return this
    }
    this.merge = obj => {
      Object.keys(obj).forEach(key => {
        const val = obj[val]

        // can use a merging lib, like deepmerge
        if (this.has(key)) {
          const existing = this.get(key)
          return this.set(key, [existing, val])
        }
        return this.set(key, val)
      })
    }
    return this
  }
}
```
