# CLAUDE.md - UIOutline Unity Project Documentation

## Project Overview

**UIOutline** is a Unity UI component library that provides dynamic outline generation for UI elements. The project enables developers to create customizable outlines around Unity UI elements with various visual effects including glow, dashed lines, and animated patterns.

### Key Features
- Dynamic mesh generation for rounded rectangle outlines
- Customizable outline width, corner radius, and segment density
- Two shader variants: full-featured (`UIOutline`) and simplified (`UIOutlineSimple`)
- Support for animated textures with configurable tiling and speed
- Gradient falloff and inner glow effects
- Alpha boost and edge softening controls

### Technology Stack
- **Engine**: Unity 2020.3.13f1
- **Language**: C# (Unity scripting)
- **Shaders**: CG/HLSL (created with Amplify Shader Editor v1.8.8)
- **Rendering**: Unity UI (uGUI) system
- **License**: Public Domain (Unlicense)

---

## Codebase Structure

```
UIOutline/
├── Assets/
│   ├── Materials/           # Pre-configured material instances
│   │   ├── UIOutline_Block_Gold.mat
│   │   ├── UIOutline_Dash_Green.mat
│   │   ├── UIOutline_Glow_Blue.mat
│   │   ├── UIOutline_Glow_Green.mat
│   │   ├── UIOutline_Glow_Red_Wavy.mat
│   │   └── UIOutline_Triangle_Grey.mat
│   ├── Scenes/              # Example scene demonstrating usage
│   │   └── SampleScene.unity
│   ├── Scripts/             # Core C# component
│   │   └── UIOutline.cs
│   ├── Shaders/             # Shader files for rendering
│   │   ├── UIOutline.shader         # Full-featured shader
│   │   └── UIOutlineSimple.shader   # Simplified shader
│   └── Textures/            # Texture assets for outline patterns
│       ├── Block.psd
│       ├── Dash.psd
│       ├── Grad.psd
│       ├── Outline.psd
│       ├── Outline_Wavy.psd
│       ├── Solid.psd
│       ├── Triangle.psd
│       └── btn-tiny-*.png   # Button texture variants
├── Packages/                # Unity package dependencies
│   ├── manifest.json
│   └── packages-lock.json
├── ProjectSettings/         # Unity project configuration
└── UserSettings/            # User-specific Unity settings
```

### Directory Purposes

- **Assets/Materials/**: Contains `.mat` files that are pre-configured instances of the UIOutline shaders with different textures and settings
- **Assets/Scripts/**: Single-script component implementation (`UIOutline.cs`)
- **Assets/Shaders/**: Shader source files compatible with Unity's built-in render pipeline
- **Assets/Textures/**: PSD source files and PNG textures used for outline patterns
- **Assets/Scenes/**: Example implementation showing various outline configurations

---

## Core Components

### 1. UIOutline.cs (`Assets/Scripts/UIOutline.cs`)

**Purpose**: Main component that generates outline meshes dynamically.

**Key Characteristics**:
- Inherits from `MaskableGraphic` (Unity UI base class)
- Requires `CanvasRenderer` component
- Implements procedural mesh generation via `OnPopulateMesh()`

**Inspector-Exposed Properties**:
```csharp
[SerializeField] Texture m_Texture;                    // Outline pattern texture
[SerializeField, Range(0f, 500f)] float _outlineWidth; // Width of the outline
[SerializeField, Range(0f, 500f)] float _cornerRadius; // Corner rounding radius
[SerializeField, Range(1, 20)] int _cornerSegments;    // Corner smoothness
[SerializeField, Range(0f, 1f)] float _mappingBias;    // UV mapping bias
[SerializeField] bool _fillCenter;                     // Fill center with geometry
```

**Mesh Generation Algorithm** (Assets/Scripts/UIOutline.cs:27-127):
1. Clamps corner radius to prevent overflow
2. Calculates offset corners based on radius
3. Generates vertices along edges and rounded corners
4. Creates UV coordinates for texture mapping
5. Builds triangle indices for rendering
6. Supports two modes: outline-only or filled center

**Important Methods**:
- `OnPopulateMesh(VertexHelper vh)`: Core mesh generation logic
- `OnRectTransformDimensionsChange()`: Triggers mesh rebuild on size changes

### 2. UIOutline.shader (`Assets/Shaders/UIOutline.shader`)

**Purpose**: Full-featured shader with dual texture scrolling and advanced effects.

**Shader Properties**:
```hlsl
_MainTex         // Outline pattern texture
_InsideColor     // Inner edge color
_OutsideColor    // Outer edge color
_Falloff         // Gradient falloff power (0-10)
_InnerGlow       // Inner glow intensity (0-1)
_AlphaBoost      // Alpha multiplier (0-5)
_SoftenEdgeWidth // Edge softening amount (0-1)
_SpeedA          // First texture scroll speed (Vector2)
_SpeedB          // Second texture scroll speed (Vector2)
_TilingA         // First texture tiling (Vector2)
_TilingB         // Second texture tiling (Vector2)
```

**Visual Features**:
- Dual-layered texture scrolling for animated effects
- Gradient falloff from outer to inner edge
- Configurable edge softening
- Color interpolation based on alpha
- UI clipping and stencil support

### 3. UIOutlineSimple.shader (`Assets/Shaders/UIOutlineSimple.shader`)

**Purpose**: Simplified single-texture variant for better performance.

**Key Differences from UIOutline.shader**:
- Single texture layer instead of dual layers
- Single `_Speed` and `_Tiling` properties
- Reduced shader complexity
- Lower performance overhead

---

## Development Workflows

### Adding UIOutline to a Unity UI Element

1. Select a UI GameObject in the hierarchy
2. Add the `UIOutline` component
3. Assign a texture to the `m_Texture` field
4. Create or assign a material using `UIOutline` or `UIOutlineSimple` shader
5. Adjust outline width, corner radius, and segments

### Creating Custom Outline Materials

1. **Create Material**:
   - Right-click in Project window → Create → Material
   - Select shader: `PicoTanks/UI/UIOutline` or `PicoTanks/UI/UIOutlineSimple`

2. **Configure Properties**:
   - Assign `MainTex` (outline pattern texture)
   - Set `InsideColor` and `OutsideColor`
   - Adjust `Falloff` for gradient smoothness
   - Configure animation speed and tiling if desired

3. **Apply to UIOutline Component**:
   - Assign material to the component's material field

### Modifying the Core Component

**When editing UIOutline.cs**:
- Maintain the inheritance from `MaskableGraphic`
- Always call `SetVerticesDirty()` when properties change
- Ensure UV coordinates are properly calculated for texture mapping
- Test with both `_fillCenter` enabled and disabled
- Verify corner clamping works for extreme aspect ratios

### Shader Editing Notes

**Important**: Shaders were created with Amplify Shader Editor (ASE).
- Source node graph data is embedded in shader comments (`/*ASEBEGIN` to `ASEEND*/`)
- Can edit shaders directly without ASE, but graph will be lost
- For visual editing, ASE plugin is required (http://amplify.pt/unity/amplify-shader-editor)
- Preserve stencil and UI clipping code when modifying

---

## Coding Conventions

### C# Style
- **Naming**:
  - Private fields: `_camelCase` with underscore prefix
  - Serialized fields: `_camelCase` with `[SerializeField]` attribute
  - Public properties: `PascalCase`
- **Formatting**: Unity/Microsoft C# conventions
- **Comments**: Minimal; code is self-documenting

### Shader Conventions
- **Namespace**: `PicoTanks/UI/` shader path prefix
- **Properties**: `PascalCase` for display names
- **Uniforms**: Match property names with underscore prefix
- **Stencil Settings**: Standard Unity UI stencil configuration
- **Render Queue**: `Transparent` queue for UI rendering

### Asset Naming
- **Materials**: `UIOutline_[Pattern]_[Color].mat` (e.g., `UIOutline_Glow_Blue.mat`)
- **Textures**: Descriptive names (e.g., `Outline.psd`, `Dash.psd`)
- **Scenes**: `SampleScene.unity` for examples

---

## Common Tasks

### Task: Add New Outline Effect

1. **Create Texture** in `Assets/Textures/`:
   - Design pattern in Photoshop or similar tool
   - Export as PSD or PNG
   - Import to Unity with proper texture settings

2. **Create Material** in `Assets/Materials/`:
   - Use existing shader (`UIOutline` or `UIOutlineSimple`)
   - Configure colors and animation parameters

3. **Test** in SampleScene:
   - Add to existing UI element
   - Verify appearance at different resolutions

### Task: Optimize Performance

**For Better Performance**:
- Use `UIOutlineSimple.shader` instead of `UIOutline.shader`
- Reduce `_cornerSegments` value (lower = fewer vertices)
- Avoid `_fillCenter = true` if center fill isn't needed
- Minimize texture size and use texture atlasing

### Task: Debug Mesh Generation Issues

**Common Issues**:
- **Distorted corners**: Check `_cornerRadius` clamping logic (line 33)
- **UV stretching**: Verify circumference calculation (line 46-47)
- **Missing triangles**: Review triangle index generation (line 107-126)
- **Performance**: Profile with Unity Profiler, check vertex count

**Debugging Approach**:
1. Enable wireframe view in Scene window
2. Log vertex count: `Debug.Log($"Verts: {vh.currentVertCount}")`
3. Test with extreme values (very small/large outlines)
4. Verify calculations with simple rectangular shapes first

### Task: Extend Component Functionality

**Adding New Features**:
1. Add serialized field with `[SerializeField]` attribute
2. Call `SetVerticesDirty()` in property setter
3. Use new property in `OnPopulateMesh()` calculations
4. Consider performance impact on mesh generation

**Example - Adding Outline Thickness Variation**:
```csharp
[SerializeField, Range(0f, 1f)] float _thicknessVariation = 0f;

// In OnPopulateMesh:
float thickness = _outlineWidth * (1f + _thicknessVariation * Mathf.Sin(angle));
```

---

## Technical Details

### Mesh Generation Mathematics

**Corner Vertex Calculation** (UIOutline.cs:62-63):
```csharp
var angle = (float)i / _cornerSegments * Mathf.PI / 2f + Mathf.PI * 0.5f - Mathf.PI * c * 1.5f;
var direction = new Vector3(Mathf.Cos(-angle), Mathf.Sin(-angle), 0f);
```
- Creates evenly distributed vertices around 90° corner arcs
- Rotates appropriately for each of 4 corners

**UV Mapping** (UIOutline.cs:55-83):
- U-coordinate progresses 0→1 around entire perimeter
- V-coordinate: 0 at inner edge, 1 at outer edge
- Accounts for corner arc length vs straight edge length

### Shader Pipeline

**UIOutline.shader Rendering Flow**:
1. **Vertex Shader**: Pass-through transformation
2. **Fragment Shader**:
   - Sample two scrolling textures (lines 130-137)
   - Average texture samples (line 140)
   - Calculate gradient falloff (line 139)
   - Lerp between texture and solid based on inner glow (line 140)
   - Apply alpha boost and edge softening (line 142)
   - Interpolate inner/outer colors (line 143)
   - Apply UI clipping (line 148)

**Stencil Configuration**:
- Standard Unity UI stencil for masking support
- Allows proper nesting in scroll views and mask components

### Performance Characteristics

**Vertex Count** (for outline with no center fill):
```
vertices = (cornerSegments + 1) * 4 * 2 + 2
```
Example: 4 corner segments = 42 vertices

**With Center Fill**:
```
vertices = (cornerSegments + 1) * 4 * 3 + 3
```
Example: 4 corner segments = 63 vertices

**Fill Rate**: Depends on outline width and screen coverage
**Shader Complexity**: Medium (dual texture sampling in full version)

---

## Unity Package Dependencies

The project uses standard Unity packages (see `Packages/manifest.json`):

**Key Dependencies**:
- `com.unity.ugui` (1.0.0): Core Unity UI system
- `com.unity.textmeshpro` (3.0.6): Text rendering
- `com.unity.modules.ui` (1.0.0): UI module

**IDE Support**:
- Rider, Visual Studio, VS Code integrations included

---

## Git Workflow

### Branching Strategy
- Work on feature branches: `claude/[feature-name]-[session-id]`
- Main branch for stable releases
- Never push directly to main without review

### Ignored Files (`.gitignore`)
- Unity Library, Temp, Obj, Build folders
- Generated .csproj, .sln files
- IDE-specific files (.vs/, .idea/)
- User settings and crash reports

### Commit Message Style
Based on git history:
- Concise, descriptive messages
- Examples: "Updated the readme file. Minor project adjustments."
- Focus on what changed and why

---

## AI Assistant Guidelines

### When Working with This Codebase

1. **Read Before Modifying**:
   - Always read `UIOutline.cs` before suggesting changes
   - Understand mesh generation flow before modifying vertex logic

2. **Preserve Functionality**:
   - Maintain backward compatibility with existing materials
   - Don't break shader properties that materials depend on
   - Test both fill modes (`_fillCenter` true and false)

3. **Performance Awareness**:
   - Consider vertex count impact when modifying mesh generation
   - Suggest `UIOutlineSimple` for performance-critical scenarios
   - Profile changes that affect `OnPopulateMesh()`

4. **Unity-Specific Considerations**:
   - Respect Unity serialization requirements (`[SerializeField]`)
   - Call appropriate dirty flags (`SetVerticesDirty`, `SetMaterialDirty`)
   - Understand Unity UI rendering order and Canvas sorting

5. **Shader Editing Caution**:
   - Don't modify ASE metadata comments unless regenerating
   - Preserve UI stencil and clipping code
   - Test in actual Unity UI context (not just material preview)

### Common User Requests

**"Add pulsing animation"**:
- Can be done via shader `_Speed` animation or C# material property updates
- Shader approach is more performant

**"Support non-rounded rectangles"**:
- Set `_cornerRadius = 0` and `_cornerSegments = 1`

**"Gradient along outline path"**:
- Modify shader to use UV.x instead of gradient falloff
- Edit fragment shader color interpolation logic

**"Different thickness on different sides"**:
- Requires significant mesh generation changes
- Add per-side width properties
- Modify vertex position calculations in OnPopulateMesh

---

## Troubleshooting

### Issue: Outline not visible
- **Check**: Material assigned to UIOutline component
- **Check**: Texture assigned to material
- **Check**: Alpha values in InsideColor/OutsideColor
- **Check**: Canvas rendering mode and camera setup

### Issue: Corners look jagged
- **Solution**: Increase `_cornerSegments` (1-20 range)
- **Trade-off**: Higher values = more vertices = lower performance

### Issue: UV stretching/distortion
- **Cause**: Aspect ratio not accounted for in UV calculation
- **Check**: `_mappingBias` value affects UV distribution
- **Debug**: Visualize UVs using a test texture with clear grid

### Issue: Performance problems
- **Profile**: Use Unity Profiler to identify bottleneck
- **Optimize**: Reduce corner segments, use simpler shader
- **Consider**: Object pooling if creating/destroying many outlines

---

## Example Use Cases

From `SampleScene.unity`, the project demonstrates:

1. **Glowing Outlines**: Using gradient textures with high alpha boost
2. **Dashed Borders**: Using repeating dash patterns with tiling
3. **Animated Outlines**: Scrolling textures with `_Speed` properties
4. **Solid Borders**: Using solid textures with color variation
5. **Shaped Buttons**: Triangle patterns with custom textures

---

## Additional Resources

- **Amplify Shader Editor**: http://amplify.pt/unity/amplify-shader-editor
- **Pico Tanks** (related project): https://www.picotanks.com/
- **Unity UI Documentation**: https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/index.html
- **Unity Shader Reference**: https://docs.unity3d.com/Manual/SL-Reference.html

---

## Project History

- **Unity Version**: 2020.3.13f1
- **ASE Version**: v1.8.8 rev 14
- **License**: Public Domain (Unlicense)
- **Related Project**: Pico Tanks (mobile game)

This component was created as a reusable UI system for the Pico Tanks game and released as open-source for the Unity community.

---

## Version Information

**Current State**: Stable release with example scene
**Last Updated**: Based on git history - recent README updates and project adjustments
**Compatibility**: Unity 2020.3+ (may work with newer versions with minor adjustments)

---

*This documentation is intended for AI assistants working with the UIOutline codebase. It provides comprehensive context for understanding, modifying, and extending the project while maintaining code quality and Unity best practices.*
