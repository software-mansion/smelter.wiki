The web renderer allows you to render websites within the compositor. It's capable of embedding inputs provided in [`input_pads`](https://github.com/membraneframework/video_compositor/wiki/API-%E2%80%90-nodes#web-renderer) into a website. You can find a working example of the web renderer [here](https://github.com/membraneframework/video_compositor/blob/4b60a4a4f6db3e68240b8063015ef10ac27eddd8/examples/web_renderer.rs#L77).

## Web renderer walkthrough
To demonstrate the capabilities of the web renderer, we'll guide you through creating a simple scene. Provided inputs will be rendered onto a canvas. Compositor provides a built-in function called [`register_inputs`](#register_inputs) which accepts canvas element IDs as arguments and maps them to their corresponding node IDs from [`input_pads`](https://github.com/membraneframework/video_compositor/wiki/API-%E2%80%90-nodes#web-renderer) field.

```html
<html lang="en">
  <body>
    <canvas id="example"></canvas>
  <body>
  <script>
    register_inputs(
      "example", // <- ID of the canvas
      // ..
    );
  </script>
</html>
```

Before the website can be used, you need to make it accessible to Video Compositor. This can be accomplished by either hosting it on a server or making it accessible in the file system.

Now, you can register the web renderer instance using the following request:

```typescript
{
  type: "register",
  entity_type: "web_renderer",
  instance_id: "example_web_renderer",
  url: "file:///index.html",
  resolution: {
    width: 1920,
    height: 1080,
  },
}
```

- `instance_id`: A unique name for the renderer, used for referencing the renderer.
- `url`: The URL of the website, starting with `http://`, `https://`, or `file://`.

Finally, you can incorporate the web renderer instance into your scene using the following request:

```typescript
{
  type: "update_scene",
  nodes: [
    {
      type: "web_renderer",
      node_id: "web_1",
      instance_id: "example_web_renderer",
      input_pads: ["input_1"],
    },
  ],
  outputs: [
    {
      output_id: "output_1",
      input_pad: "web_1",
    },
  ],
}
```
- `input_1` provided in `input_pads` refers to some existing input stream. You can leave the  `input_pads` empty if you don't want to embed anything.
## Global Options
During compositor [initialization](https://github.com/membraneframework/video_compositor/wiki/API-%E2%80%90-general#init), you can define the global options for the web renderer:

```typescript
WebRendererOptions = {
  init: boolean,       // default: true
  disable_gpu: boolean // default: false
}
```

- `init` (default: true): Enables support for the web renderer. If set to `false`, attempting to register any transformation using the web renderer will fail.
- `disable_gpu` (default: false): Disables GPU website rendering. Using CPU instead of GPU may lead to decreased performance and potential rendering issues.

## `register_inputs`

```typescript
function register_inputs(...ids: string[]): void
```

Accepts arguments representing [canvas](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/canvas) 's [element ID](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/canvas). The function maps the passed element IDs to node IDs provided in [`input_pads`](https://github.com/membraneframework/video_compositor/wiki/API-%E2%80%90-nodes#web-renderer).
The function should be called as soon as possible. If the compositor isn't able to map the node ID to the canvas's element ID the web renderer won't render that input.
`register_inputs` can be called multiple times if you need to change the mapping. 