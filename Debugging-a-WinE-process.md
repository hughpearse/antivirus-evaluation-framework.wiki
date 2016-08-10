To debug a WinE process, launch the process with trace turned on. Wine processes can be launched in debug mode.
> mknod /tmp/debug_pipe p

> env WINEDEBUG=+all wine ./bin/malloc.exe &>/tmp/debug_pipe

The debug output can be supervised in a separate terminal using the following command.
> cat /tmp/debug_pipe > wine-trace.log