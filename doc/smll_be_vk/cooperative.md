[smll_be_vk](README.md) / **cooperative**

# smll_be_vk.cooperative

cooperative matrices of a device, which products of 16-bit operands run on where it has a size the shaders are built for

the matrix sizes a device multiplies differ between vendors and between formats, and a shader states both in its types.
so each size in use in a format is one module in matrix/ and one row of SIZES. a device lists its sizes with the fastest
first, and gets the first one that has a module in each format. everything about a size is in its row, and the shader
body, the pass after it and the choice of a product read it from there

Source: [`src/cooperative.mach`](../../src/cooperative.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Size`](#size) | `rec` | one size of matrices, as a product of rows by contracted elements with contracted elements by columns |
| [`Offer`](#offer) | `rec` | what a device offers |
| [`Features`](#features) | `rec` | features of a device, chained in a query of what it has or in a request for what the matrices need |
| [`Plan`](#plan) | `rec` | tile and split-K configuration for one cooperative-matrix product |

| Functions | |
| :--- | :--- |
| [`offered`](#offered) | whether a device multiplies matrices in any format |
| [`extensions`](#extensions) | extensions the matrices of a device need |
| [`request`](#request) | ask for the features the matrices of a device need, in a chain for its creation |
| [`offer`](#offer-1) | what a device offers, which is nothing without the extension, a feature its shaders need or a size with a module |
| [`large_limit`](#large_limit) | fewest large tiles required to pick block_large for a product |
| [`plan`](#plan-1) | choose tile size and split-K count for a cooperative-matrix product |
| [`shared`](#shared) | matrices of a device in the format both operands of a product share, or nil |
| [`packed_format`](#packed_format) | matrices of a device in the format of the activations of a packed product, or nil |
| [`packed_way`](#packed_way) | whether cooperative matrices should run a tiled packed product |
| [`way`](#way) | the way cooperative matrices read a tiled product, or NONE where another kernel takes it |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `FORMATS` | `u32` | `2` | formats of the matrices a product multiplies, whose sums are in single in each |
| `HALF` | `u32` | `0` |  |
| `BFLOAT` | `u32` | `1` |  |
| `WAYS` | `u32` | `4` | how the matrices are read, by whether the elements of each operand lie side by side along the contraction or the outputs |
| `NONE` | `u32` | `WAYS` |  |
| `SUMS` | `usize` | `8388608` | sums scratch holds at most, a larger product running without a split of its contraction |
| `LARGE_TILES` | `usize` | `48` | fewest large tiles a product takes instead of small ones, where the small ones read an operand unprefetched |
| `SMALL_LIMIT` | `usize` | `512` | fewest large tiles on native wide-subgroup devices where both operands lie along the contraction (way == 3), below which block_small keeps full 128-byte cache lines and avoids wave tails |
| `ALIGNMENT` | `usize` | `16` | bytes the shaders read at once, which a device may want aligned to as many |

## Types

### Size

```mach
pub rec Size {
    format: u32;
    high:   u32;
    deep:   u32;
    wide:   u32;
    code:   ptr;
    bytes:  usize;
}
```

one size of matrices, as a product of rows by contracted elements with contracted elements by columns

| Field | Type | |
| :--- | :--- | :--- |
| `format` | `u32` | elements of the first and second matrix |
| `high` | `u32` | rows of the first matrix and of the sums |
| `deep` | `u32` | columns of the first matrix and rows of the second |
| `wide` | `u32` | columns of the second matrix and of the sums |
| `code` | `ptr` | words of its module |
| `bytes` | `usize` | bytes of its module |

### Offer

```mach
pub rec Offer {
    sizes:  [FORMATS]*Size;
    lanes:  u32;
    native: u32;
    groups: u32;
}
```

what a device offers

| Field | Type | |
| :--- | :--- | :--- |
| `sizes` | `[FORMATS]*Size` | matrices it multiplies fastest in each format among those with a module, nil where it has none |
| `lanes` | `u32` | requested subgroup size, 32 where supported for wide native subgroups |
| `native` | `u32` | the device's native subgroupSize |
| `groups` | `u32` | most subgroups of a workgroup |

### Features

```mach
pub rec Features {
    bfloat: vk.lib.vk.PhysicalDeviceShaderBfloat16FeaturesKHR;
    matrix: vk.lib.vk.PhysicalDeviceCooperativeMatrixFeaturesKHR;
    newest: vk.lib.vk.PhysicalDeviceVulkan13Features;
    newer:  vk.lib.vk.PhysicalDeviceVulkan12Features;
    older:  vk.lib.vk.PhysicalDeviceVulkan11Features;
}
```

features of a device, chained in a query of what it has or in a request for what the matrices need

### Plan

```mach
pub rec Plan {
    large:  u1;
    splits: usize;
    gx:     usize;
    gy:     usize;
    chunk:  usize;
}
```

tile and split-K configuration for one cooperative-matrix product

| Field | Type | |
| :--- | :--- | :--- |
| `large` | `u1` | whether the 128x128 tile is selected |
| `splits` | `usize` | number of split-K chunks dispatched along axis z |
| `gx` | `usize` | workgroups along output columns |
| `gy` | `usize` | workgroups along output rows |
| `chunk` | `usize` | contraction elements handled by each split-K chunk |

## Functions

### offered

```mach
pub fun offered(o: *Offer) u1
```

whether a device multiplies matrices in any format

### extensions

```mach
pub fun extensions(o: *Offer, names: **u8) u32
```

extensions the matrices of a device need

| Parameter | |
| :--- | :--- |
| `names` | receives up to FORMATS names |
| **returns** | how many |

### request

```mach
pub fun request(o: *Offer, f: *Features) ptr
```

ask for the features the matrices of a device need, in a chain for its creation

### offer

```mach
pub fun offer(api: *vk.lib.vk.InstanceDispatch, physical: vk.lib.vk.PhysicalDevice, version: u32, scratch: *smll.tensor.Tape) Offer
```

what a device offers, which is nothing without the extension, a feature its shaders need or a size with a module

| Parameter | |
| :--- | :--- |
| `version` | Vulkan version of the device |
| `scratch` | tape for the lists the driver fills |

### large_limit

```mach
pub fun large_limit(o: *Offer, way: u32) usize
```

fewest large tiles required to pick block_large for a product

on native 64-lane devices (e.g. Radeon 8060S / RDNA3.5, 40 CUs) running in 32 lanes, block_large with both
operands along the contraction (way == 3, BK = 32) loads 64-byte half cache lines across 8 strided rows with
twice as many barriers and leaves wave tails below 512 tiles, whereas block_small (BK = 64) loads full
128-byte cache lines and keeps all cores busy; native 32-lane devices (e.g. RTX 2080 SUPER) prefer
block_large from LARGE_TILES

| Parameter | |
| :--- | :--- |
| `o` | cooperative offer of the device |
| `way` | operand layout returned by way() |
| **returns** | minimum large tiles required to select block_large |

### plan

```mach
pub fun plan(c: *smll.backend.Command, size: *Size, groups: u32, max_z: usize, large_min: usize, step_k: usize) Plan
```

choose tile size and split-K count for a cooperative-matrix product

| Parameter | |
| :--- | :--- |
| `c` | product command |
| `size` | cooperative matrix size in use |
| `groups` | subgroups available per workgroup on the device |
| `max_z` | maximum workgroups allowed along dispatch axis z |
| `large_min` | fewest large tiles required to pick the 128x128 tile |
| `step_k` | contraction step each split-K chunk aligns to |

### shared

```mach
pub fun shared(o: *Offer, c: *smll.backend.Command) *Size
```

matrices of a device in the format both operands of a product share, or nil

### packed_format

```mach
pub fun packed_format(o: *Offer, c: *smll.backend.Command) *Size
```

matrices of a device in the format of the activations of a packed product, or nil

### packed_way

```mach
pub fun packed_way(c: *smll.backend.Command, size: *Size) u1
```

whether cooperative matrices should run a tiled packed product

| Parameter | |
| :--- | :--- |
| `c` | tiled packed product |
| `size` | matrices of the device in the format of its activations, or nil |

### way

```mach
pub fun way(c: *smll.backend.Command, size: *Size) u32
```

the way cooperative matrices read a tiled product, or NONE where another kernel takes it

| Parameter | |
| :--- | :--- |
| `c` | tiled product whose operands are shared across the outputs of a tile |
| `size` | matrices of the device in the format of its operands, or nil |

