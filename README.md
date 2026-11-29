# SigmaOS-arch-update

Update notifier and management. Inspired by Arch Linux `arch-update`.

## Overview

`sigmaos-arch-update` checks for and installs system updates with desktop notifications. It provides a simple interface to keep your SigmaOS system up to date.

## Features

- **Update checking**: Check for available updates without installing
- **Update installation**: Install updates with confirmation
- **Desktop notifications**: Get notified about updates
- **Verbose output**: Detailed information about updates
- **Force mode**: Skip confirmation for automated updates

## Installation

```bash
./tools-sigmaos.sh install
```

## Usage

```bash
# Check for updates
sigmaos-arch-update --check

# Install updates
sigmaos-arch-update --install

# Check with notification
sigmaos-arch-update --check --notify

# Force update without confirmation
sigmaos-arch-update --install --force

# Verbose output
sigmaos-arch-update --check --verbose
```

## Options

| Option | Description |
|--------|-------------|
| `-c, --check` | Check for updates without installing |
| `-i, --install` | Install available updates |
| `-f, --force` | Force update even if not necessary |
| `-v, --verbose` | Verbose output |
| `-n, --notify` | Send desktop notification |
| `-h, --help` | Show this help |

## Integration

This tool integrates with:
- `sigmaos-checkupdates` for update checking
- `sigmaos-update-system` for system update management
- Desktop notification system for alerts

## See Also

- [SigmaOS-checkupdates](https://github.com/AaryanSinghChauhan09/SigmaOS-checkupdates) - Check for updates
- [SigmaOS-update-system](https://github.com/AaryanSinghChauhan09/SigmaOS-update-system) - System update manager
- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) - Pacman wrapper
