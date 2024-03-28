![before](https://github.com/32bitkid/sci.js/assets/73438/a58e922d-4ca0-4bd0-8c68-7ac128f3ba36)
![after](https://github.com/32bitkid/sci.js/assets/73438/93639527-c89b-4e57-acef-43f0bf895ed3)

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