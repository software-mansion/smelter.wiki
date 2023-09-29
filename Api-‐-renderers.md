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
RegisterShaderRequest = {
  type: "register",
  entity_type: "shader",
  shader_id: string,
  source: string,
  fallback_strategy: FallbackStrategy,
}
```


### Web renderer

```typescript
RegisterWebRendererRequest = {
  type: "register",
  entity_type: "web_renderer",
  url: string,
  resolution: string,
  fallback_strategy: FallbackStrategy,
}
```

### Image

```typescript
RegisterImageRequest = {
  type: "register",
  entity_type: "image",
  asset_type: "png" | "jpeg" | "gif" | "svg",
  url: string,
  resolution?: string,
}
```