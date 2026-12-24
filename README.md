# LESLIE V3.8 - Task 3: Multi-touch controls

Changes from Task 2:
- Each finger/pointer is tracked by pointerId; movement, jump, and shoot may be held simultaneously.
- Keyboard and touch inputs have separate state, preventing one input release from canceling another.
- Pointer cancellation, focus loss, tab hiding, pause and restart clear held inputs.
- Pointer capture keeps a pressed button active until release, even if the finger drifts.
- Original game physics, collisions, level and graphics are unchanged.

Test on real iPhone after HTTPS deployment. Edge device emulation cannot prove simultaneous multi-finger behavior.

Visuals in this game were generated with Microsoft Copilot.
