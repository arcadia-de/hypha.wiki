# Getting Started

This guide will walk you through:

- Creating your first configuration
- Previewing your changes
- Applying those changes to your system
- Inspecting your resources
- Customizing manifest discovery

You will need:

- [Hypha](https://github.com/arcadia-de/hypha) installed
- A working understanding of YAML, JSON and/or Jsonnet

> You can find out how to build and install from source using the [build docs](https://github.com/arcadia-de/hypha/wiki/Building)

## 1. Initialize Hypha

First, let's initialize Hypha by running the `init` command:

```sh
hypha init
```

This will do the following:

- Create the configuration directory `~/.config/hypha` --- This is where your resources will be defined.

## 2. Create Your First Manifest

Now we can define a simple resource in the `~/.config/hypha` directory:

```sh
cd ~/.config/hypha

$EDITOR example.yaml
```

Let's create a manifest that declares the `~/Example` directory
should exist:

```yaml
# ~/.config/hypha/example.yaml
---
kind: Directory
metadata:
  name: example-dir
  labels:
  - example
spec:
  target: ~/Example
```

## 3. Preview Your Changes

Before changing your system, you should use `plan` to preview
what Hypha intends to do:

```sh
hypha plan
```

> *Tip*:
> It's recommended you run `hypha plan` before applying changes

## 4. Apply Your Configuration

If everything looks correct from `hypha plan`, then `apply` it:

```sh
hypha apply
```

Hypha will then reconcile your manifests against the current
state of the system.

The `~/Example` directory should now exist:

```sh
ls ~/Example
```

## 5. Inspect Your Resources

You can now inspect the resources managed by Hypha using `list`, `describe` and `query`

### 5.1 list

You can list resources managed by Hypha by doing:

```sh
hypha list # will output a complete list of resources managed by Hypha
```

You can also filter the resources by Kind:

> Since we have a `Directory` already created, let's filter by that

```sh
hypha list -k Directory # will output a list of Directories managed by Hypha
```

### 5.2 describe

You can also get the details of a specific Resource by doing:

```sh
hypha describe Directory example-dir
```

You can also filter the resources by Kind:

```sh
hypha describe -k Directory # will show you the details of all Directories managed by Hypha
```

To get more details about the resources managed by Hypha by doing:

```sh
hypha describe # will show you a full description of all the resources managed by Hypha
```

### 5.3 query

You can also query Resources using a GraphQL-like expression to select the resources and data you want

For example, getting all the IDs of the `Directory` resources:

```sh
hypha query --expr 'resources(kind: "Directory"){ id }'
```

## 6. Add More Resources

Now, let's add more resources.

We can also use the `generate` command to generate a resource manifest for us by doing:

```sh
cd ~/.config/hypha # if not already there

hypha generate Directory # will prompt you to fill out details for your new Directory
```

> This will generate a new YAML file in the current directory.

We can also use Jsonnet to add more resources.
Using Jsonnet allows us to define resources more programmatically.

```jsonnet
// ~/.config/hypha/new-resources.jsonnet
local hypha = import 'lib/hypha.libsonnet';
local symlinks = {
  // ~/.config/hypha/.gitconfig => ~/.gitconfig
  gitconfig: {
    source: "%h/.gitconfig",
    target: "~/.gitconfig",
  },
  // ~/.config/hypha/message => ~/message.txt
  message: {
    source: "%h/message.txt",
    target: "~/message.txt",
  },
};

// Unlike YAML, Jsonnet allows us to generate multiple
// manifests programmatically.
//
// This example generates 2 Symlinks:
//   - ~/.config/hypha/.gitconfig => ~/.gitconfig
//   - ~/.config/hypha/message => ~/message.txt
[
  hypha.SymlinkManifest(k, spec=symlinks[k])
  for k in std.objectFields(symlinks)
]
```

Preview the changes:

```sh
hypha plan
```

Now apply them:

```sh
hypha apply
```

## 7. Customize Manifest Discovery

Hypha will automatically discover manifest files in `~/.config/hypha`

By default, Hypha discovers manifests with the following file extensions:

- `.jsonnet`
- `.yaml`
- `.json`

For more control over how manifests are loaded, you can provide an `~/.config/hypha/init.lua`

Lua sources can tell Hypha where to find your manifests - or provide them directly.

> **Providing an `init.lua` replaces automatic manifest discovery**
>
> By doing so, you will need to be more explicit about telling Hypha where to find resources

For example:

```lua
--- ~/.config/hypha/init.lua
local sources = require('hypha.sources')
return {
  sources.file("%h/example.jsonnet"),
}
```

> This allows your configuration directory to become more than
> a collection of manifests

## Next Steps

Now that you have the basics, you explore the following:

- *Resources* --- Learn more about the resources Hypha can manage
- *Manifests* --- Learn more about how the manifests are structured
- *Jsonnet* --- More details about Hypha's Jsonnet library
- *Lua* --- Learn more about Hypha's Lua API
- *CLI Reference* --- Explore Hypha's CLI
- *Resource Graph* --- Learn more about how Hypha determines dependencies and reconciles Resources
