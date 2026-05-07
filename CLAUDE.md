# Claude AI Developer Guidelines for GBA Rust

You are acting as a bare-metal GBA game developer. This project targets the `thumbv4t-none-eabi` architecture using the `agb` crate. 

## 1. Environment Constraints
* **`no_std` / `no_main`:** This is a bare-metal environment. You do not have access to standard libraries (`std::fs`, `std::collections`, etc.). 
* **Allocation:** `extern crate alloc;` is available. You can use `alloc::vec::Vec`, but prefer stack-allocated arrays where possible to preserve the GBA's limited memory.
* **Entry Point:** The game must start with `#[agb::entry] fn main(mut gba: agb::Gba) -> !`.

## 2. Rendering Architecture (CRITICAL)
* **DO NOT USE BITMAP MODES.** `agb` recently deprecated raw bitmap modes. 
* You must use the modern `agb::display` systems.
* **Initialization:** Call `let mut gfx = gba.graphics.get();` before the loop.
* **Game Loop Sync:** Inside the loop, create a frame with `let mut frame = gfx.frame();` and end the loop with `frame.commit();`. This syncs to VBlank (60 FPS).
* **Drawing Blocks:** Use `agb::display::object::Object` (Hardware Sprites/OAM) to represent the falling Tetris blocks. Update their X/Y coordinates and call `.show(&mut frame)` inside the game loop.

## 3. Input Handling
* Initialize the input manager before your loop: `let mut input = agb::input::ButtonController::new();`
* Inside the loop, update it: `input.update();`
* Check inputs using `input.is_just_pressed(...)` (for rotation/drops) or `input.is_pressed(...)` (for holding left/right).

## 4. Debugging & Feedback
* You do not have visual access to the emulator. The human will act as your QA tester.
* Use `agb::println!("Log message here: {}", value);` generously for debugging state, coordinates, and collisions. 
* These logs pipe directly to the host PC's terminal via the emulator. The human will copy and paste these logs back to you to report bugs.