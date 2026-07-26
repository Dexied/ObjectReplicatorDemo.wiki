Welcome to the ObjectReplicatorDemo wiki!

***
***

# Installing the plugin


***


# Introduction

With this plugin you can replicate UObject inside a component.
The plugin consists of an object and a component:

* **``ReplicatedObject``** - This is a replicated object, within which any variables can also be replicated. When creating this object, try to specify the owner as the same Actor in which the ReplicatedObjectContainer component is located.

* **``ReplicatedObjectContainer``** - This is a component that contains an array of replicated objects. This component already has a set of functions for working with an array, with automatic registration of objects for replication.

