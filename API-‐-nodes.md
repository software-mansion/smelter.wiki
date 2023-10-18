### Shader

```typescript
ShaderNode {
  type: "shader",

  node_id: NodeId,
  input_pads: Array<NodeId>,
  resolution: Resoltion,
  fallback_id?: NodeId,

  shader_id: string,
  shader_params?: Array<ShaderParam>,
}

ShaderParam = 
  | { type: "f32", value: number }
  | { type: "u32", value: number }
  | { type: "i32", value: number }
  | { type: "list", value: Array<ShaderParam> }
  | { type: "struct", value: Array<ShaderParam & { field_name: string }> }

```

See [shader documentation](https://github.com/membraneframework/video_compositor/wiki/Shader) to learn more.

- `input_pads` - List of inputs that will be available in the shader. Inside the shader source, those inputs will be available as textures. The number of textures needs to be constant, so if you have less than 16 inputs, small 1x1 empty textures are passed instead. Example shader code:

  ```wgsl
  @group(0) @binding(0) var textures: binding_array<texture_2d<f32>, 16>;
  ```


- `shader_id` - Id of a previously registered [shader](https://github.com/membraneframework/video_compositor/wiki/Api-%E2%80%90-renderers#shader).
- `shader_params` - Parameters passed to the shader. This object needs to match the structure of a type defined in shader sources. Example shader code:

  ```wgsl
  struct ExampleUserDefinedParams {
      example_value: f32,
  }
  @group(1) @binding(0) var<uniform> example_user_provided_params: ExampleUserDefinedParams;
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

See [web renderer documentation](https://github.com/membraneframework/video_compositor/wiki/Web-renderer) to learn more.

### Text renderer

```typescript
TextNode {
  type: "text",

  node_id: NodeId,
  input_pads: Array<NodeId>,
  fallback_id?: NodeId,

  content: string,
  font_size: number, 
  line_height?: number, // default: TextNode.font_size
  color_rgba?: string, // default: "#FFFFFFFF", color of text
  background_color_rgba?: string, // default: "#00000000"
  font_family?: string, // default: "Verdana"
  style?: "normal" | "italic" | "oblique", // default: "normal"
  align?: "left" | "right" | "justified" | "center", // default: "left"
  wrap?: "none" | "glyph" | "word",  // default: "none"
  weight?: "thin" | "extra_light" | "light" | "normal" | "medium" | "semi_bold" | "bold" | "extra_bold" | "black" // default: "normal"

  dimensions: TextDimensions;
}

TextDimensions = 
  | { type: "fixed", width: number, height: number }
  | { type: "fitted", max_width?: number, max_height?: number }
  | { type: "fitted_column", width: number, max_height?: number }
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

#### - `transform_to_resolution`

```typescript
Options =
  | { strategy: "stretch", resolution: Resolution }
  | { strategy: "fill", resolution: Resolution  }
  | {
      strategy: "fit",
      resolution: Resolution, 
      background_color_rgba?: string, // default: "#FFFFFFFF"
      horizontal_alignment?: "left" | "right" | "center" | "justified",
      vertical_alignment?: "top" | "bottom" | "center" | "justified",
    };

Resolution = { width: number, height: number };
```

#### - `fixed_position_layout`

```typescript
Options = {
  texture_layouts: Array<TextureLayout>
  resolution: {
    width: number,
    height: number,
  },
  background_color_rgba?: string, // default: "#FFFFFFFF"
}

TextureLayout {
  top?: Coord,
  bottom?: Coord,
  left?: Coord,
  right?: Coord,
  rotation?: number, // default: 0.0
  scale?: number, // default: 1.0
}

Coord = string
```

- `Coord` should be an integer with the suffix `px` (pixels) or `%` (percent)

- texture_layouts
  - `texture_layouts[].top` - Distance between the top edge of an input and the top edge of the target texture.
  - `texture_layouts[].bottom` - Distance between the bottom edge of an input and the bottom edge of the target texture.
  - `texture_layouts[].left` - Distance between the left edge of an input and the left edge of the target texture.
  - `texture_layouts[].right` - Distance between the right edge of an input and the top right of the target texture.
  
  
- `texture_layouts[].top`/`texture_layouts[].bottom` - Exactly one of those values is required. Values are mutually exclusive.
- `texture_layouts[].left`/`texture_layouts[].rigth` - Exactly one of those values is required. Values are mutually exclusive.

#### - `tiled_layout`

```typescript
Options = {
  resolution: Resolution,
  margin?: number,
  padding?: number,
  horizontal_alignment?: "left" | "right" | "center" | "justified",
  vertical_alignment?: "top" | "bottom" | "center" | "justified",
  tile_aspect_ratio?: [number, number],
  background_color_rgba?: string,
}

Resolution = { width: number, height: number };
```

#### - `mirror_image`

```typescript
Options = {
  mode?: "horizontal" | "vertical" | "horizontal-vertical",
}
```

#### - `corners_rounding`

```typescript
Options = {
  border_radius: string
}
```