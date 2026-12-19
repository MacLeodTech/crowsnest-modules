# Security policy

Modules here are YAML that CrowsNest turns into containers, ports and mounts on someone's server, signed with the
publisher key. A bad module can therefore matter.

## Reporting a vulnerability

Please report it privately through GitHub: the **Security** tab, then **Report a vulnerability**. Don't open a
public issue for it. Include the module, what it does, and what it exposes.

## What counts

- A module that mounts host paths, publishes ports, or runs an image beyond what its game needs.
- A module pointing at an image or URL that is not the game's official or well-known one.
- A signature that doesn't match its `module.yaml`, or a way to get an unsigned or altered module installed.
- A leak of the publisher key (rotate it and tell me).
