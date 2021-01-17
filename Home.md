## Development Guidelines

* Be as portable as possible, striving to use ```stdint```, ```stdbool``` etc.
* Avoid ```malloc```.
* Create tests for every functionality.

## Project Structure

```text
/
| .vscode               : VS Code configurations
|-- lib
    |-- include         : Includes that can be used by dependent projects
    |-- private_include : Includes that only the library can use
    |-- src             : Implementation files
|-- test                : Test runner and tests
```
