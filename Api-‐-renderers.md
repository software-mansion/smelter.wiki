## Renderer

[Renderers](https://github.com/membraneframework/video_compositor/wiki/Main-concepts#renderers) need to be registered first before they are used in the scene.

```typescript
RegisterRequest = {
  type: "register",
  entity_type: "shader" | "web_renderer" | "image",
  ...
}
``` 

### Shader

```typescript
RegisterShader = {
  type: "register",
  entity_type: "shader",
  shader_id: string,
  source: string,
  fallback_strategy: FallbackStrategy,
}
```


### Web renderer

```typescript
RegisterWebRenderer = {
  type: "register",
  entity_type: "web_renderer",
  instance_id: string,
  url: string,
  resolution: {
    width: number,
    height: number,
  },
  embedding_method: "chromium_embedding" | "native_embedding_over_content" | "native_embedding_under_content",
  fallback_strategy: FallbackStrategy,
}
```

### Image

```typescript
RegisterImage = {
  type: "register",
  entity_type: "image",
  image_id: string,
  asset_type: "png" | "jpeg" | "gif" | "svg",
  url: string,
  resolution?: {
    width: number,
    height: number,
  },
}
```