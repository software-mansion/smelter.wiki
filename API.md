### Init request

```typescript
Init {
    type: "init",
    web_renderer: {
        init: boolean
    },
    framerate: number,
    stream_fallback_timeout_ms?: number // default: 1000
}
```

Init request triggers initial setup of a compositor. It defines values that can not be dynamically changed.

- `web_renderer.init` - Enable web renderer support. If false attempt to register any transformation that is using web renderer will fail.
- `framerate` - Target framerate of the output streams.
- `stream_fallback_timeout_ms` (default: 1000) - Timeout that defines when compositor should switch to fallback or black screen if input stream stopped sending frames.

***

### Update scene

```typescript
UpdateScene {
    type: "update_scene",
    nodes: Array<Node>,
    outputs: Array<Output>,
}

Node {
    type: "shader" | "web_renderer" | "text_renderer" | "builtin",
    node_id: NodeId,
    input_pads: Array<NodeId>,
    fallback_id?: NodeId,
    ...
}

Output {
    output_id: string,
    input_pad: NodeId,
}

NodeId = string
```

Configures new scene for the compositor. Defines set of transformations and how inputs are routed through them.

- `nodes` - List of nodes in the pipeline. Each node defines how inputs are converted into an output.


- `nodes[].node_id` - Id of a node.
- `nodes[].input_pads` - List of node ids that identify nodes needed for current node to render. Actual meaning of that list depend on specific node implementation.
- `nodes[].fallback_id` - Id of a node that will be used instead of current one if fallback is triggered.
- `nodes[].*` - other params depend on the node type. See [Api - nodes](https://github.com/membraneframework/video_compositor/wiki/API-%E2%80%90-nodes) for more.


- `outputs[].output_id` - Id of an already registered output stream. See `RegisterOutputStream`.
- `outputs[].input_pad` - Id of a node that will be used to produce frames for output `output_id`.

***

### Register input stream

```typescript
RegisterInputStream {
    type: "register",
    entity_type: "input_stream",
    input_id: string,
    port: number
}
```

`RegisterInputStream` request defines RTP stream that compositor should listen for.

- `input_id` - Identifier that can be used in `UpdateScene` request to connect that stream to transformations or outputs.
- `port` - UDP port that the compositor should listen for stream.

***

### Register output stream

```typescript
RegisterOutputStream {
    type: "register",
    entity_type: "output_stream",
    output_id: string,
    port: number,
    ip: string,
    resolution: {
        "width: number,
        "height: number,
    },
    encoder_settings: {
        preset: EncoderPreset
    }
}

EncoderPreset =
    | "ultrafast"
    | "superfast"
    | "veryfast"
    | "faster"
    | "fast"
    | "medium"
    | "slow"
    | "slower"
    | "veryslow"
    | "placebo"
```

`RegisterOutputStream` request defines were compositor should send the output stream. 

- `output_id` - Identifier that can be used in `UpdateScene` request to assign a node that will be used to produce frames for a stream.
- `port` / `ip` - UDP port and IP where compositor should send the stream. 
- `resolution` - Output resolution in pixels.
- `encoder_settings.preset` - Preset for an encoder. See `FFmpeg` [docs](https://trac.ffmpeg.org/wiki/Encode/H.264#Preset) to learn more.
