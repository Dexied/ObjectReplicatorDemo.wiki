Welcome to the ObjectReplicatorDemo wiki!

***
***

# Installing the plugin

1. Download the ObjectReplicator plugin in FAB and then enable it in your project.

<img width="649" height="445" alt="image" src="https://github.com/user-attachments/assets/33bd2786-043b-4f04-9066-9a36ba4ba164" />

<img width="1188" height="650" alt="image" src="https://github.com/user-attachments/assets/2714c141-4399-45c0-9b93-2d6ee1320196" />

2. If you downloaded the plugin from another source, place it in your project folder. The plugin path will look like this: **``YourProject/Plugins/ObjectReplicator``**


***


# Introduction

With this plugin you can replicate UObject inside a component.
The plugin consists of an object and a component:

* **``ReplicatedObject``** - This is a replicated object, within which any variables can also be replicated. When creating this object, try to specify the owner as the same Actor in which the ReplicatedObjectContainer component is located.

* **``ReplicatedObjectContainer``** - This is a component that contains an array of replicated objects. This component already has a set of functions for working with an array, with automatic registration of objects for replication.

