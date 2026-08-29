# Packages

The Package resource represents a package that should be installed and managed by Hypha.

```yaml
kind: Package
metadata:
  name: git
spec:
  name: git
```

## Fields

### `metadata.name`

The Hypha resource identity.

```yaml
metadata:
  name: git
```

This is the name used when referring to the resource:

```text
Package/git
```

### `spec.name`

The package name understood by the package manager.

```yaml
spec:
  name: git
```

The resource name and package-manager name may differ.

## Package manager

Hypha provides a unified Package resource while allowing the controller to select the appropriate package manager.

A configuration can therefore describe:

```yaml
kind: Package

metadata:
  name: ripgrep

spec:
  name: ripgrep
```

without embedding package-manager-specific commands in the manifest.

The package manager may be explicitly selected or automatically detected depending on configuration and platform.

## Adoption

An existing package can be adopted:

```bash
hypha adopt package git
```

Hypha observes the current package-manager state and generates an appropriate Package manifest.

## Drift

If a managed package is removed outside Hypha, the resource becomes drifted.

A subsequent:

```bash
hypha status
```

can report the drift, while:

```bash
hypha plan
```

shows the operation required to restore the desired state.
