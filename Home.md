# ⛓ chain-able

[![NPM version][chain-able-npm-image]][chain-able-npm-url]
[![MIT License][license-image]][license-url]
[![fliphub][gitter-badge]][gitter-url]
[![flipfam][flipfam-image]][flipfam-url]

[chain-able-npm-image]: https://img.shields.io/npm/v/chain-able.svg
[chain-able-npm-url]: https://npmjs.org/package/chain-able
[license-image]: http://img.shields.io/badge/license-MIT-blue.svg?style=flat
[license-url]: https://spdx.org/licenses/MIT
[gitter-badge]: https://img.shields.io/gitter/room/fliphub/pink.svg
[gitter-url]: https://gitter.im/fliphub/Lobby
[flipfam-image]: https://img.shields.io/badge/%F0%9F%8F%97%20%F0%9F%92%A0-flipfam-9659F7.svg
[flipfam-url]: https://www.npmjs.com/package/flipfam

> interfaces that describe their intentions

# expressive

### traditional
```js
class Traditional {
  build(index, name, object) {
    this.index = index
    this.name = name
    this.object = object
  }
}
const classico = new Traditional()
classico.build(1, 'string', {object: true})
```

### fluent
```js
class Chain extends Chainable {
  constructor(parent) {
    super(parent)
    this.extend(['index', 'name', 'object'])
  }
}
const chain = new Chainable()
  .index(1)
  .name('string')
  .object(true)
```

# 🏰 benefits

writing an api using chain-able means writing a single fluent api, but getting 3 apis as a result!
- 🍉 persistable, rehydratable, & transferrable configurations
- ⛓ fluent/chainable api
- 🍦 vanilla object syntax

# 🎁 features
- ▶️◀️ easy deep merging
- 👂 observable
- 🏗 customizable
  - 🔌 extendable
  - 🎼 composable
  - 🍚 mixins
  - ⚙ configurable
- 🌐 api
  - 💆 seamless native integration
  - 🍭 iteratable
  - ☮️ compatible
  - 🗣 expressive
- 🕵 debuggable
- 🤖 transformable
  - traversable
  - remappable
- 🛂 validation
- 🙌 agnostic
- ⚡ performant & tiny (15kb gzip)
- 💪 powerful
  - 👾 simplifications of the complex
  - dot-prop
  - nestable factories
  - tap
  - alias
