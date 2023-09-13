### Scene

The scene is a set of nodes that defines a set of transformations. Dependencies between nodes define an order of processing. Some of the nodes are designated as outputs, they will be used to produce output RTP streams.

Example scene:
```json
{
    "nodes": [
        {
            "node_id": "example_node_1",
            "type": "example_transformation",
            "input_pads": [
                "example_input_1"
            ],
        },
    ],
    "outputs": [
        {
            "output_id": "example_output_1",
            "input_pad": "example_node_1"
        }
    ]
}
```

In the example above we are defining a single node (`"example_node_1"`) that takes input stream `"example_input_1"` and applies some transformation. The resulting image produced by this node will be sent to the output stream `"example_output_1"`.

> Note: `"example_output_1"` and `"example_input_1"` would need to be registered before they are used in scene definition.

### Node

Node is a core part of the scene. It represents an entity that is producing frames. Most nodes use provided inputs to generate their output image, while others do not take any inputs. We can divide nodes into a few categories:
- Nodes that apply some effect on an image, for example, mirror image, or adding rounded corners.
- Nodes that combine multiple inputs into one, for example, creating a tailed/grid layout of inputs.
- Nodes that do not use inputs at all, for example, rendering text, displaying static images, or GIFs. 

### Input/Output streams

Input and output streams are RTP streams that the compositor is sending or receiving. You need to register them first before they can be used for anything. See [`RegisterInputStream`](https://github.com/membraneframework/video_compositor/wiki/API-%E2%80%90-general#register-input-stream) / [`RegisterOutputStream`](https://github.com/membraneframework/video_compositor/wiki/API-%E2%80%90-general#register-output-stream) for more details.

An input stream after it is registered can be used in the scene definition. You can use it via the `input_pads` field in the same way as any other node. RTP stream should be started after it's registered, but before it's used in the scene definition. If you start your RTP stream and immediately after that you send an [`UpdateScene`](https://github.com/membraneframework/video_compositor/wiki/API-%E2%80%90-general#update-scene) request, then you might get a few frames of a new scene without that input. If you want to make sure that you are changing a scene after RTP stream already reached the compositor, then you can use our [Query API](http:://todo.todo/) to achieve that.

An output stream registration prepares the pipeline, but the first frames will be sent after it's used in scene definition. It should work if you start listening for an output stream before updating a scene, but it's recommended to do that before the output is even registered.

### Renderers

Renderers are entities that are capable of producing frames (potentially based on some provided input). The renderer could be a WGSL shader, web renderer instance, or an image. They are not directly part of the scene definition. Instead, they are used by nodes to implement a transformation.

Example of node that is using `shader` renderer:
```json
{
    "node_id": "example_node_1",
    "type": "shader",
    "shader_id": "example_shader_1"
    "input_pads": [
        "example_node_2"
    ],
},
```
Node "example_node_1" is a transformation that applies shader `"example_shader_1"` that was previously registered. Shader will have access to the image that was rendered by "example_node_2".

Example of node that is using `image` renderer:
```json
{
    "node_id": "example_node_1",
    "type": "image",
    "image_id": "example_image_1"
    "input_pads": [],
},
```
Node `"example_node_1"` renders image `"example_image_1"` that was previously registered. It's static image, so nothing should be passed via `input_pads`.

### Fallback

Fallback is a mechanism that allows the user to specify an alternative node to use for rendering if the original node fails to produce a frame.

All nodes should always produce a frame when all inputs are provided, so the only way for an output frame to be missing is if they depend on input streams or nodes that depend on them. When an input stream stops or is behind for some reason, the compositor will keep sending the last received frame, but if that last frame is older than `stream_fallback_timeout_ms` (defined in the init request), then no frames are passed and a node that depends on that input needs to handle that.

When a node does not receive a frame on one of its input pads it can handle it in 2 ways. Render it anyway without that frame, or stop producing frames on its own output. Behavior is specific for a node type, for example, a `shader` node will provide an option to the user to select a fallback strategy, but `builtin` transformation like `transform_to_resolution` will always stop producing frames when input ones are missing.

When a node fails to produce a frame, the compositor will attempt to produce frames using fallback implementation (if one is provided). If `fallback_id` field is defined on that node, then the compositor will try to render it. If render produces a new frame, then it will be passed to other nodes instead of the original node. In cases when there is no fallback or fallback does not produce a frame, the missing frame is propagated from node to node. If empty input is propagated all the way to the output node then it will produce black screen on the output.



