# Rt:Stream Remote Path Input Policy

The local PC Companion validates remote ROM paths and quotes paths for OpenSSH SFTP batch commands. Both paths now reject Unicode control, format and surrogate characters, not just CR/LF/NUL.

This includes tabs, escape characters, bidirectional overrides and zero-width formatting characters. Rejecting them avoids invisible or terminal-like input being interpreted differently by the UI, logs, Python path checks and the remote SFTP command parser.

The host regression covers representative control and format characters. It does not contact a real SSH server; strict host-key checking, configured ROM-root confinement and physical transfer tests remain separate gates.
