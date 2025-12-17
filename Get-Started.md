# Get Started

This page is for **this repo’s** interpreter (C# / .NET).

## Requirements

- **.NET SDK 10** (the project uses `TargetFramework=net10.0` in `DreamBerd.csproj`).  
  If you don’t have .NET 10, you can temporarily change the target to `net9.0` or `net8.0` (as long as used APIs remain compatible).

## Clone

```bash
git clone <THIS-REPO-URL>
cd <repo-folder>
```

## Build

```bash
dotnet build -c Release
```

## Run a script

We use `*.dberd` as the default file extension.

```bash
dotnet run -c Release -- path/to/script.dberd
```

Repo example scripts:
- `dreamberd_tests.dberd`
- `stdlib_demo.dberd`
- `test_when.dberd`

## REPL

Run without arguments:

```bash
dotnet run -c Release
```

REPL behavior:
- **empty line** = execute the buffered code
- type `exit` to quit

## Common first program

```dreamberd
print("Hello from DreamBerd")!
```
