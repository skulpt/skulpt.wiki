####Skulpt Processing notes
Note: My sensibilites are somewhat offended by using functions (e.g. `width()`) to access fields, so I'm not listing those options here.

Changes:
- `frameRate(x)`, set frame rate
- `environment.frameRate`, get frame rate
- `environment.width`, `screen.width`, not `width`
- `environment.height`, `screen.height`, not `height`
- `environment.frameCount`, not `frameCount`
- `environment.online`
- `environment.focused`
- `mouse.pressed`, not `mousePressed`
- `environment.keyPressed`, not `keyPressed`
- `mouse.x`, not `mouseX`
- `mouse.y`, not `mouseY`
- `mouse.px`, not `pmouseX`
- `mouse.py`, not `pmouseY`


Notes:
- *Must* use Python's `math` module