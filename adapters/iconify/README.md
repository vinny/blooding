# blooding_iconify

Optional adapter connecting `blooding_core` tokens to [`blood-iconify`](https://github.com/vinny/blood-iconify) (`blood_iconify` / `blood_iconify_ui`).

It provides `IconSize`, `rgb_to_hex_string`, and `ThemedIconSpec` (`icon_primary`, `icon_colored`) so Blooding apps can pass theme-resolved sizes and hex colors directly into `blood_iconify.RenderOptions` and `blood_iconify_ui.icon_with`.

This package **does not** duplicate IconifyJSON parsing, alias resolution, transforms, catalog metadata, or raster caching.

## Usage with `blood_iconify_ui`

Add both `blooding_iconify` and `blood_iconify_ui` to your app's `package.blood`:

```blood
deps: [
    Dep { name: "blooding_core", source: .Path { path: "deps/blooding" } },
    Dep { name: "blooding_iconify", source: .Path { path: "deps/blooding/adapters/iconify" } },
    Dep { name: "blood_iconify", source: .Git { url: "https://github.com/vinny/blood-iconify" } },
    Dep { name: "blood_iconify_ui", source: .Git { url: "https://github.com/vinny/blood-iconify", subdir: "adapters/ui" } },
]
```

Then build the spec from your active Blooding theme and forward it to `blood_iconify_ui.icon_with`:

```blood
let spec = blooding_iconify.icon_primary("lucide:check", .Md, theme)
let opts = blood_iconify.RenderOptions {
    width: spec.size_px.to_i32()
    height: spec.size_px.to_i32()
    color: spec.color_hex
    ..blood_iconify.RenderOptions.default()
}
let raster = blood_iconify_ui.icon_with(mut store, mut cache, spec.id, opts)?
```
