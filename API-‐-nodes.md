### Shader

```typescript
ShaderNode {
    type: "shader",

    node_id: NodeId,
    input_pads: Array<NodeId>,
    fallback_id?: NodeId,

    shader_id: string,
    shader_params?: Array<ShaderParams>,
}

ShaderParam {
    type: "f32" | "u32" | "i32" | "list" | "struct",
    value: JSON,
}
```

### Web renderer

```typescript
WebRendererNode {
    type: "web_renderer",

    node_id: NodeId,
    input_pads: Array<NodeId>,
    fallback_id?: NodeId,

    instance_id: string,
}
```

### Text renderer

```typescript
TextNode {
    type: "text_renderer",

    node_id: NodeId,
    input_pads: Array<NodeId>,
    fallback_id?: NodeId,

    content: string,
    font_size: number, 
    line_height?: number, // default: TextNode.font_size
    color_rgba?: string, // default: "#FFFFFFFF"
    font_family?: string, // default: "Verdana"
    style?: "normal" | "italic" | "oblique", // default: "normal"
    align?: "left" | "right" | "justified" | "center", // default: "left"
    wrap?: "none" | "glyph" | "word",  // default: "none"
}
```

### Image

```typescript
WebRendererNode {
    type: "image",

    node_id: NodeId,
    input_pads: Array<NodeId>,
    fallback_id?: NodeId,

    image_id: string,
}
```

### Built-in transformations

```typescript
BuiltinTransformationNode {
    type: "built-in",

    node_id: NodeId,
    input_pads: Array<NodeId>,
    fallback_id?: NodeId,

    transformation: Transformation,
    ...
}

Transformation = 
    | "transform_to_resolution"
    | "fixed_position_layout"
    | "tiled_layout"
    | "mirror_image"
    | "corners_rounding"
```

Transformation specyfic options:

- `transform_to_resolution`

