## Overview

All import and export operations in Phobos use the internal **TODOL**[Robot Dictionary](Robot%20Dictionary) as an interface. When exporting, the dictionary is compiled from the model in the Blender scene and then translated into the specified output format. Similarly, when importing, the dictionary is compiled from the imported data and then serves as a template to derive the Blender representation. This architecture makes it relatively simple to write new import and export functions for various file formats.
