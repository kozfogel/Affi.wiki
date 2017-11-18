Welcome to the Affi wiki!

This Tool Checks every 5 seconds for Processes with certain names and change their CPU affinity to given value.

How to use?

in the same Folder as "affi.exe" create a file named: "affi.txt"

In this file you can define the process, and affinity. For example:

notepad:0011
wordpad:11

now start "affi.exe" and it will check for "wordpad" und "notepad", if the process is startet, it will set notepad to cpu Cores 2 and 3 - wordpad to cores 0 and 1