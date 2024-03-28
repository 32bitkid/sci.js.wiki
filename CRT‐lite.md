[before.webm](https://github.com/32bitkid/sci.js/assets/73438/f62b603d-8c7f-4f9b-8ba4-fda82c3e88f4)
[after.webm](https://github.com/32bitkid/sci.js/assets/73438/b5c13a47-6470-4322-a020-fa4c5a78af96)

## Example

```ts
import { createCrtRenderer } from '@4bitlabs/crt-lite';

// Setup the canvas element to draw to.
const target = document.getElementById('target');
const { update } = createCrtRenderer(canvasEl);

// Get some image data
const source = document.getElementById('source');
const ctx = source.getContext('2d');
/* draw whatever you want */
const imgData = ctx.getImageData(0, 0, ctx.width, ctx.height);

//🪄🎩🐰
update(imgData);
```