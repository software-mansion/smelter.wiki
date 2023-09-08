### Init request

```typescript
{
    "type": "init",
    "web_renderer": {
        "init": boolean
    },
    "framerate": number,
    "stream_fallback_timeout_ms": number
}
```

### Update scene

```typescript
{
    "type": "update_scene",
    "nodes": [
        {
            "node_id": "example_node_1",
            "type": string,
            "fallback_id": string,
            "input_pads": [
                "example_node_2"
            ],
            ...
        },
        ...
    ],
    "outputs": [
        {
            "output_id": "example_output_1",
            "input_pad": "example_node_1"
        }
    ]
}
```

### Register input stream

```typescript
{
    "type": "register",
    "entity_type": "input_stream",
    "input_id": "example_input_1",
    "port": number
}
```

### Register output stream

```typescript
{
    "type": "register",
    "entity_type": "output_stream",
    "output_id": string,
    "port": number,
    "ip": string,
    "resolution": {
        "width": number,
        "height": number,
    },
    "encoder_settings": {
        "preset": string
    }
}
```