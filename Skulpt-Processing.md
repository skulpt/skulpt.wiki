####Skulpt Processing

The goal of Skulpt Processing is to provide close compatibility with the Python mode of Processing, as documented here: http://py.processing.org/reference/

However, Processing's Python mode has some differences between the Processing Java version that are not well documented. For example, in Java Processing, `frameRate` can be both a value (to see frame rate) and a function (to set the frame rate).

There are a few Python implementations for writing Processing sketches, but no standards for dealing with those items that can't be ported. Here is a list of some Python Processing implementations:

1. http://py.processing.org/reference/ - Uses Jython, and can use official Processing Java libraries
1. https://code.google.com/p/pyprocessing/ - Uses CPython and OpenGL
1. http://calicoproject.org/Calico_Processing - written in C#, used by IronPython, IronRuby, C#, etc.

Each implementation has adapted the incompatible parts of Java Processing differently. If there is a consensus, we will use that.

Differences between Java Processing and Skulpt Processing:

1. You must use the run() function to start the process. 
1. noLoop() will jump out of the loop
1. Skulpt Processing does not implement any of the standard math functions, like sqrt, min, max. Use standard Python functions, or import the math module.

Here is a table that lists the functional differences between the two implementations:
Use | Java Processing | Skulpt Processing
----|-----------------|------------------
set frame rate | `frameRate(FPS)` | `frameRate(FPS)`
get frame rate | `frameRate` | `environment.frameRate`
get screen width | width | `environment.width` or `screen.width`
get screen height | height | `environment.height` or `screen.height`
get/set frame count | frameCount = FPS | `environment.frameCount = FPS`
online? | n/a | `environment.online`
focused? | n/a | `environment.focused`
get mouse pressed | `mousePressed` | `mouse.pressed`
get key pressed | `keyPressed` |`environment.keyPressed`
get mouse x |  `mouseX` | `mouse.x`
get mouse y | `mouseY` | `mouse.y`
get previous mouse x | `pmouseX`| `mouse.px`
get previous mouse y | `pmouseY` | `mouse.py`

You may define any of the following special functions which will automatically be used:

1. draw()
1. setup()
1. mouseMoved()
1. mouseClicked()
1. mouseDragged()
1. mouseMoved()
1. mouseOut()
1. mouseOver()
1. mousePressed()
1. mouseReleased()
1. keyPressed()
1. keyReleased()
1. keyTyped()
