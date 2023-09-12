### Shader

```typescript
ShaderNode {
    node_id: NodeId,
    input_pads: Array<NodeId>,
    fallback_id?: NodeId,
    type: "shader",
    shader_id: string,
    shader_params?: Array<ShaderParams>,
}

ShaderParam {
    type: "f32" | "u32" | "i32" | "list" | "struct",
    value: JSON,
}
```
