# Resources

For an Overview of **design patterns in Rust** please visit:

- [rust-unofficial/patterns](https://rust-unofficial.github.io/patterns/patterns/)

For writing **idiomatic Rust code** visit:

- [rust-unofficial/idiomatic](https://rust-unofficial.github.io/patterns/idioms/index.html)

# Usage in this project

> [!NOTE]
> **TODO:** Link crate specific usage of design patterns here

## Crate `engine-config`

### Builder Pattern with Validation

with `RenderConfig` and `RenderConfigBuilder`

```rust
let camera = Camera::new(800, 600, 1.0).unwrap();
let sphere = Sphere::new([1.0, 2.0, 3.0], 2.0, [0.5, 0.5, 0.5]).unwrap();
let builder = RenderConfigBuilder::new()
  .camera(camera) // Returns RenderConfigBuilder
  .spheres(vec![sphere]);
let config = builder.build().unwrap();
```

### New Type for Vec3

Sending data to the GPU requires a C-like representation and exact control over the memory layout. To improve usability, we introduce the Newtype Pattern to fix the following:

Before:

```rust
#[repr(C)]
#[derive(Clone, Copy, Pod, Zeroable, Debug)]
pub struct Sphere {
    pub center: [f32; 3], // Repetitive definition
    pub radius: f32,
    pub color: [f32; 3], // again
    pub _pad: [u8; 4],
}
```

After:

```rust
#[repr(C)]
#[derive(Clone, Copy, Pod, Zeroable, Debug)]
pub struct Vec3(pub [f32; 3]); // Introduces no overhead

impl Vec3 {
    // Allows neat definition of constants
    pub const ZERO: Vec3 = Vec3([0.0, 0.0, 0.0]);
    pub const ONE: Vec3 = Vec3([1.0, 1.0, 1.0]);
}

#[repr(C)]
#[derive(Clone, Copy, Pod, Zeroable, Debug)]
pub struct Sphere {
    pub center: Vec3,
    pub radius: f32,
    pub color: Vec3,
    pub _pad: [u8; 4],
}
```
