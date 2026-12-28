# Blood rejected the skyline radius

The initial native build stopped at the conditional radius in app/art.blood. Blood 0.0.25 reported untyped_literal, so no profile was generated. The existing README was untouched. Check the integer type and repeat the build, lint and rendering checks.

The lookup for `blood untyped_literal type variable still open` returned unrelated system load guidance. The diagnostic specifically pointed to the untyped integer branches in the star loop.

Resolved by declaring the radius as u64. The two literal branches had no concrete type before interpolation. `BLOOD_CC=clang-19 blood build app -o target/profile` succeeded, lint found zero issues, and all three generated SVGs passed XML validation and rendered in Chrome. The compiler already diagnoses this case directly. No new repair script is needed.
