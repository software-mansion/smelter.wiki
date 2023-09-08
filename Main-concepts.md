### Scene

Scene is a set of interconnected nodes that define set of transformations and which of those nodes should be used to produce output streams.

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

In the example above we are defining single node (`"example_node_1"`) that takes input stream `"example_input_1"` and applies some transformation. Resulting image produced by this node will be sent to output stream `"example_output_1"`.

> Note: `"example_output_1"` and `"example_input_1"` would need to be registered before it's used in scene definition.

### Node

Node is a core part of the scene. It represents single transformation on one or more other nodes or input streams that is producing single output image.

### Input/Output streams

TODO

### Renderers

Renderers are entities that are capable of producing frames (potentially based on some provided input). Renderer could be a WGSL shader, web renderer instance or image. They are not directly part of the scene definition, instead they are used by nodes to implement transformation.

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
