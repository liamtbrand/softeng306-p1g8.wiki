# Architectural Design

![DataFlow Diagram](https://github.com/liamtbrand/softeng306-p1g8/wiki/DataFlow%20Diagram.jpg)

## Topics

### Modules

- [Argument Parsing Module](./Argument-Parsing-Module)
  - Module to parse cli arguments and create Config objects.
- [DOT File Handler Module](./DOT-File-Handler-Module)
  - Module to read TaskGraph objects from file to memory, and write Schedule objects from memory to disk.
- [Task Graph Module](./Task-Graph-Module)
  - Module to create immutable representations of Task Graphs.

- [Algorithm Architecture](./Algorithm-Architecture)