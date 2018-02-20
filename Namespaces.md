# Introduction

All things in data packs, _(excluding [[pack.mcmeta]])_, are defined inside a namespace. They can be seen as sub-data packs inside a larger data pack.

# `minecraft`

The default namespace is `minecraft` all the vanilla recipies, structures, etc. are defined in this namespace. If you want to override a vanilla recipe,structure, etc. this you must do it in the namespace `minecraft` located inside your data pack at `data/minecraft/...`

# Usage

Referring to an entry defined in a namespace can be done with  `{namespace}:{entry}` for example if you want to use the wool tag defined in the `minecraft` namespace you would use `minecraft:wool`. if no namespace is specified the default `minecraft` namespace

# Notes

* Namespaces can be nested and accessed using `{namespace}/{subspace}:`