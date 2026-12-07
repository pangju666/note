```toml
# Read the optimization guideline for more details: https://tauri.app/concept/size/#cargo-configuration  
[profile.release]  
codegen-units = 1  
lto = true  
#opt-level = 3  
opt-level = "s"  
#panic = "abort"  
strip = true
```