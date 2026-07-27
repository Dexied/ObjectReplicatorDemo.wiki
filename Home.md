Welcome to the ObjectReplicatorDemo wiki! If the images are not displayed correctly, open them in a new tab!

***
***

# Installing the plugin

1. Download the ObjectReplicator plugin in FAB and then enable it in your project.

<img width="649" height="445" alt="image" src="https://github.com/user-attachments/assets/33bd2786-043b-4f04-9066-9a36ba4ba164" />

<img width="1188" height="650" alt="image" src="https://github.com/user-attachments/assets/2714c141-4399-45c0-9b93-2d6ee1320196" />

2. If you downloaded the plugin from another source, place it in your project folder. The plugin path will look like this: **``YourProject/Plugins/ObjectReplicator``**


***
***


# Introduction

With this plugin you can replicate UObject inside a component.
The plugin consists of an object and a component:

* **``ReplicatedObject``** - This is a replicated object, within which any variables can also be replicated. When creating this object, try to specify the owner as the same Actor in which the ReplicatedObjectContainer component is located.

* **``ReplicatedObjectContainer``** - This is a component that contains an array of replicated objects. This component already has a set of functions for working with an array, with automatic registration of objects for replication.


***

You can use a replicated object for different systems, for example, to create inventory or various effects (buffs, debuffs).

***
***

# Example

Now, as an example, we will create a simple inventory system.

***

1. Create a new blueprint that inherits from ReplicatedObject. I'll call it **``BP_ItemBase``**

<img width="624" height="630" alt="image" src="https://github.com/user-attachments/assets/c500fa4a-1a7a-41aa-ab1a-a20d8878615b" />

***

2. Open this blueprint and add two variables **``ItemName``** and **``ItemCount``**

<img width="379" height="418" alt="image" src="https://github.com/user-attachments/assets/4e71448e-0070-4d1e-a844-d58c824b99b5" />

***

3. Make the **``ItemCount``** variable replicated as RepNotify

<img width="485" height="726" alt="image" src="https://github.com/user-attachments/assets/6615f4e2-2086-419e-8778-9fc686954935" />

***

4. Add the **``OnItemCountUpdated``** delegate

<img width="373" height="449" alt="image" src="https://github.com/user-attachments/assets/a12d5722-fc3f-4a0b-943f-6d26dcb78a72" />

<img width="462" height="616" alt="image" src="https://github.com/user-attachments/assets/764751a9-1bbc-4c55-a97b-cdc0f0434184" />

***

5. Convert the **``OnRep_ItemCount``** function to an Event and call this delegate there.

<img width="533" height="588" alt="image" src="https://github.com/user-attachments/assets/b9df004f-d41d-4598-8702-002562c22da8" />

<img width="1152" height="890" alt="image" src="https://github.com/user-attachments/assets/08e960fc-7381-4741-9c4a-8db78b05984a" />

***

6. For convenience, add several functions to change the **``ItemCount``** variable.

<img width="881" height="461" alt="image" src="https://github.com/user-attachments/assets/9ddf5b8d-bf3b-4681-9d1f-568fdb562aee" />

<img width="1241" height="819" alt="image" src="https://github.com/user-attachments/assets/d987de10-6a6b-4a16-b6fe-4619bbdaac83" />


***

7. Also add the **``ItemTexture``** variable!

<img width="558" height="575" alt="image" src="https://github.com/user-attachments/assets/64c39376-c9fb-40ff-a8fd-f8678743dfa8" />

***

8. Create two child blueprints from **``BP_ItemBase``**. I'll call them **``BP_AppleItem``** and **``BP_WoodItem``**

<img width="430" height="758" alt="image" src="https://github.com/user-attachments/assets/6a1808ba-3190-4279-a7bb-8f9d357abab9" />

<img width="663" height="354" alt="image" src="https://github.com/user-attachments/assets/d3589b4b-30b5-496a-8c29-301ae703c3fd" />

***

9. Open these blueprints and set some values ​​there

<img width="1464" height="830" alt="image" src="https://github.com/user-attachments/assets/27f62536-521c-4983-9a66-0a7434c973f8" />

<img width="1224" height="644" alt="image" src="https://github.com/user-attachments/assets/2d53c371-fdbe-41e0-9340-cb7fdeade7a7" />


***
***

## Adding a **``ReplicatedObjectContainer``** omponent to your character.

1. Open your character and add a **``ReplicatedObjectContainer`` component to it

<img width="356" height="377" alt="image" src="https://github.com/user-attachments/assets/6ef99c64-03b4-47a5-a880-8df9dd43c04c" />

***

2. Add some test functions inside your character

<img width="564" height="610" alt="image" src="https://github.com/user-attachments/assets/5c5dff6c-a5f6-40ee-8eb1-8619400c6ddf" />

<img width="1439" height="753" alt="image" src="https://github.com/user-attachments/assets/4247873a-3898-4102-8d8f-8317d7d57c72" />


***
***

## Create widgets

1. Create two widgets, name them: **``W_Item``**, **``W_PlayerHUD``**

<img width="536" height="310" alt="image" src="https://github.com/user-attachments/assets/3cfc1c6c-7695-4890-bd47-a90545042ecf" />

***

2. Open B_Item. Add widget components in the following order.

* Border

* * HorizontalBox

* * * SizeBox

* * * * Image (ItemTexture)

* * * Text (ItemName)

* * * Text (ItemCount)

<img width="304" height="187" alt="image" src="https://github.com/user-attachments/assets/9358809b-179e-4c57-a947-d4a470e199ab" />

<img width="935" height="936" alt="image" src="https://github.com/user-attachments/assets/939d1e87-bf4a-49a1-b7d7-0e20ab79419a" />

***

3. Add the **``BP_ItemBase``** variable to W_Item and read data from it on **``EventConstruct``**. Also enable **``ExposeOnSpawn``** and **``InstanceEditable``** in the **``BP_ItemBase``** variable settings.

<img width="506" height="1002" alt="image" src="https://github.com/user-attachments/assets/b4315984-5620-4740-a1bd-2b790b10062b" />


<img width="1600" height="839" alt="image" src="https://github.com/user-attachments/assets/eed6be0c-d1c1-436e-a932-bf9df131a6dd" />


***

4. Open the **``W_PlayerHUD``** widget and add the **``VerticalBox``** there.

<img width="735" height="830" alt="image" src="https://github.com/user-attachments/assets/0f2ec7b9-751a-47e3-90b7-c87959f28b7f" />

***

5. Open the **``Graph``** in this widget and bind to the **``ReplicatedObjectContainer``** component

<img width="1638" height="984" alt="image" src="https://github.com/user-attachments/assets/062fdf5e-7573-455f-94da-ff35966883eb" />

***

6. All that's left is to create the W_PlayerHUD inside our character after initialization. Open your Character. Create a widget after Possessed event. The widget must be created on the client side.

<img width="1034" height="623" alt="image" src="https://github.com/user-attachments/assets/5efa5016-4770-468a-b3f3-a01879e2bfaa" />

***
***

## Testing

1. Run in **``PlayAsClient``** mode

<img width="1070" height="593" alt="image" src="https://github.com/user-attachments/assets/4202c084-7fb0-44ef-979a-0a0075b81a7f" />

***

2. Press buttons **``1``**, **``2``**, **``3``** to check that items are being added and everything is replicating correctly!

<img width="393" height="272" alt="image" src="https://github.com/user-attachments/assets/bbee56c9-732b-4ea8-8be1-fc1f6cd08b44" />


<img width="1919" height="1028" alt="image" src="https://github.com/user-attachments/assets/48dbde07-8b68-47b9-81ec-c2441fb9b2e4" />

**``Everything works!``**

***
***

# Additionally

1. All functions for adding and removing items from a container can be found here.

<img width="717" height="503" alt="image" src="https://github.com/user-attachments/assets/33a38681-e5c3-4f5f-ae40-77ef9fa7fc64" />

***

2. Initialization of an object must occur before adding it to a container, since after adding it to a container, this object will be duplicated and the reference to it will change.

<img width="1166" height="358" alt="image" src="https://github.com/user-attachments/assets/4ef39f9c-26be-46ad-aa1a-9833436453a3" />

***

3. You can get the correct reference to the object after adding it to the container like this:

<img width="1000" height="389" alt="image" src="https://github.com/user-attachments/assets/3025b03b-3156-4359-8e4c-b699498cecb8" />

