# Analysis of a Multi-Stage PowerShell Loader and HTTPS Shellcode Stager

* Author: Ibrahim Sulaiman Adewale | LinkedIn | GitHub
* Date: December 2026
* Environment: REMnux VM (isolated, no live contact with attacker infrastructure)
* Type: Static analysis and emulation of an obfuscated PowerShell command

## TL;DR

An encoded PowerShell command found during an investigation exercise turned out to be a three-layer, fileless loader that ends in a 32-bit HTTPS stager. Each layer decodes the next entirely in memory:

    cmd.exe starts hidden PowerShell with a Base64 (UTF-16LE) encoded command.
    The decoded wrapper decompresses a gzip stream in memory and runs it with IEX.
    The next script XOR-decrypts embedded shellcode (key 0x73), allocates RWX memory, and executes it as 32-bit code.
    The shellcode resolves Windows APIs by hash, connects to bad[.]modepush[.]io over TCP 443, ignores certificate errors, requests /EZWf, downloads the next stage into a 4 MB RWX buffer, and jumps to it.

* What this analysis establishes: the delivery chain, the C2 endpoint, and the transfer of execution to a downloaded payload.
* What it does not establish: what the final payload does or which malware family it belongs to. That stage lives on the server and was not recovered (see Limitations).
