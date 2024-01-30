Welcome to the Yk wiki!

We will call this YiKi henceforth.

# controls for the renderer

q to enable movement. wasd / mouse to move and look. shift/ctrl to rise and fall. Changing window size causes weird glitches sometimes. Press esc when this happens

Open an issue if you want to report a bug / crash / crime.
Download sdk and enable validation errors (check `ykr_common.h`) for detailed errors.

# Known Issues
1. Weird rendering issue where bg turns black and everything gets glitchy looking. A bit like windows xp multiple window bug. Press Esc if you see this. It reloads the dll. I will fix this when I get around to it.

## old
1. Non discrete gpus will likely crash since I create more descriptors than allocator allows and only discrete gpus (at least my gpu) has fallback for this. Will fix over weekend

2. I make ugly assumptions at a few places that might cause some asserts to fail. This came from ignorance. Will fix over weekend.

Both these issues are very very trivial to fix. I was able to fix them myself with 2 loc on a different computer where this failed.

However I am busy until the weekend.

**I made the changes anyway. It should work now.**