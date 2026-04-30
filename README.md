![](header.svg)

# nowhere-avatars

Deterministic SVG face avatars from a seed string. The same seed always renders the same face. Single file with zero dependencies, returns an SVG string you can drop into any frontend.

[View live avatar demo.](https://avatars.5t34k.com/)

Built for the [Nowhere forum](https://hostednowhere.com/forum), where every post needs a face derived from a Nostr pubkey. Pulled out as a standalone repo so other projects can use it.

([nowhere source](https://github.com/5t34k/nowhere))

## Install

Copy `nowhere-avatar.js` into your project. It is an ES module, no build step required.

## Usage

```js
import { generateAvatar } from './nowhere-avatar.js';

const svg = generateAvatar('any-string-seed', 48);
document.getElementById('avatar').innerHTML = svg;
```

The seed can be anything you like: a Nostr pubkey, a username, a UUID, an email.

## Matching the Nowhere forum

Nowhere passes the raw 64-character lowercase hex pubkey to `generateAvatar`, not the npub bech32 form. The two strings are different inputs and will produce different faces, so if you want the avatar to match what the Nowhere forum shows for a given identity, decode the npub to hex first:

## API

### `generateAvatar(seed, size = 48)`

Returns the full SVG markup as a string. `size` is the rendered width and height in pixels. The SVG itself uses a 0 to 100 viewBox so it scales cleanly to any size.

### `getAvatarFeatures(seed)`

Returns the chosen feature keys (eyes, mouth, gradient colors, etc.) without rendering. Useful if you want to inspect or cache traits.

### `renderAvatarSvg(selected, size, seed)`

Builds the SVG from a feature object returned by `getAvatarFeatures`. Use this when you cache feature selections elsewhere and want to skip the PRNG step on render.

## What gets randomized

Eye shape, eyebrow style, nose, mouth, and a gradient background are picked on every face. Glasses appear on roughly 35% of seeds. Freckles and cheek blush show up less often. Rare extras appear on a small percentage of seeds for variety.

Everything is derived from a hash of the seed using a small internal PRNG, so output is stable across browsers and runtimes.

## License

MIT.

![](footer.svg)
