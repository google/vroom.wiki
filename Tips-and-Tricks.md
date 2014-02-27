Writing vroom tests can require some creativity. Vroom has some support for hijacking explicit system calls from vim, but there are several things it can't fake.

## Commands and Functions
Vroom doesn't itself have any support for mocking functions or commands. You can override global functions and commands in the vroom test itself and if you use `maktaba#test#Override` to provide stub implementations for autoload functions.

## Filesystem Access
Filesystem access like `filereadable()` poses an extra challenge. There's currently no solution to mock it. The best approach is usually to create a temp directory and try to override your plugin to access any files it needs from there.

## Modifying the Plugin
Certain design decisions can lead to more testable plugins. For instance, options to disable certain fancy features can help you write simpler tests that focus on just the interesting functionality. Also, smaller composable functions can be easier to test and give you more entry points to override with dummy implementations.

It's perfectly valid to make small modifications to the plugin code solely to facilitate testing. For instance, you could promote script-local functions to autoload functions so you're able to override them from the tests (with `maktaba#test#Override`). You can also inject fixture data into your plugin with special configuration functions intended to be called only from tests (see `maktaba#syscall#SetUsableShellRegex` for an example) or, if you're using maktaba, by attaching data to the `globals` dict in the `maktaba.Plugin` dict and checking for it in plugin code. Just be careful not to overdo it and drown out the core logic of your plugin with testing fixtures.