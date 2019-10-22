# Overview

The `trait.enums` module provides enumerant classes that are specific to implemented traits

# API

### DragStyle

The `DragStyle` enumerant class defines enumerants which control the method by which a drag point is determined for a tracker.

  ```python
  CURSOR = 0      # Mouse cursor
  AVERAGE = 1     # Average of coordinates
  ENDPOINT = 2    # Nearest coordinate
  ```