# Getting started

## Prerequisites

- `make` and Docker usable without sudo (`make setup` checks this).
- Network access to fetch upstream layers.

## Build

```bash
make build
make sdk
make esdk
make swu
```

## Run

Flash a built image (this overwrites the device):

```bash
make flash DEVICE=/dev/sdX
```

## Test

Build only the WebConfig and Instrumentation recipes:

```bash
make test-wiring
```

## Troubleshooting

- The audit records gaps in bootloader-level A/B slot selection and recovery.
