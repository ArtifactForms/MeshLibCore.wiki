November 25 2020

## Blender Landscape to Minecraft Workflow

In this tutorial, I will walk you through the complete process of bringing terrain created in Blender into Minecraft.

Minecraft version: 1.16.4  
Blender version: 2.90.1

![blender_to_minecraft_01](https://github.com/user-attachments/assets/962dc0cf-cdaf-4be5-992b-f58111dae52d)

First we need to make some settings to enable landscape creation.
With blender fired up and a fresh new scene ready we open the preferences menu (Edit > Preferences).

![blender_to_minecraft_02](https://github.com/user-attachments/assets/75a54b00-2573-4c10-a858-32ed4bdcdb93)

1. Open the 'Add-ons' tab
2. Type 'landscape' into the search bar
3. Enable 'Add Mesh: A.N.T.Landscape'

![blender_to_minecraft_03](https://github.com/user-attachments/assets/2f9444c1-d9bd-4020-973e-9d7564afd227)

Get rid of the Default Cube! Select it with left mouse click (or right - depends on your blender settings) and type x on your keyboard to delete it. Easy!

![blender_to_minecraft_04](https://github.com/user-attachments/assets/aa02a5cc-c2b6-4d8f-8d4e-657ddf4e9e44)

Now we need to create a new landscape mesh. We do this by opening the Add Menu with (Shift+A) and selecting landscape.

![blender_to_minecraft_1](https://github.com/user-attachments/assets/1342429b-a207-4a9b-9f9b-aec5d3dd72d2)

This is what we get by default. A new landscape object is now added to the scene.

![blender_to_minecraft_2](https://github.com/user-attachments/assets/173674cd-a51d-4f43-ae5a-22605f18dacc)

Now we can change the landscape mesh parameters for our needs. By opening the Another Noise Tool Settings in the lower left corner of the editor. Click the arrow on the left to expand the Settings Menu.

![blender_to_minecraft_3](https://github.com/user-attachments/assets/6badd130-b6cb-46a4-82db-d2cdc96955c4)

With the Settings Menu open we have now a lot of possibilities to modify our landscape. But lets go on with the default for now.

Export the landscape as .obj (File > Export > Wavefront.obj)

![blender_to_minecraft_05](https://github.com/user-attachments/assets/9c73f784-7fc3-4699-9140-b53fdf0e6e53)

Now you can voxelize the mesh with the tool of your choice. The online voxelizer of drububu is a good way to go. But you can choose any tool that fits your preferences As long as it is able to voxelize .obj files and save it to a schematic (.schem).

Here is a list of suitable tools:

* Online Voxelizer - By Drububu
  https://drububu.com/miscellaneous/voxelizer/?out=sch

* Tinkercad - By Autodesk (Account needed)
  https://www.tinkercad.com

* Binvox - By Patrick Min
  https://www.patrickmin.com/binvox/

![blender_to_minecraft_06](https://github.com/user-attachments/assets/d045f2b2-21ca-40c2-8e74-45e7cab5bad9)

For this tutorial we keep on with the mentioned online voxelizer. Open your obj file with the voxelizer tool. Choose a size that fits your needs and export as schematic.

Save the .schem file into the schematics folder of your Minecraft Server:

`<YourServer> > plugins > (FastAsyncWorldEdit or WorldEdit) > schematics`

For larger projects I recommend to use Fast Async World Edit or FAWE for short.

Now the ingame part.

Load the schematic into your clipboard:

`//schematic load <filename>.schematic`
or
`//schematic load <filename>.schem`

and paste it without air.

`//paste -a`

![blender_to_minecraft_07](https://github.com/user-attachments/assets/aa020915-5d74-4730-b541-4f1493a3e4d7)

The terrain ingame.

![blender_to_minecraft_08](https://github.com/user-attachments/assets/f2db5dde-01a8-4a73-8b91-d2ee4f187996)

The same terrain from another angle.

![blender_to_minecraft_09](https://github.com/user-attachments/assets/73ee3dd1-feb7-4cdf-815d-4c868806e556)

In contrast to the result of height brushes the created structure is hollow inside. A hollow terrain is not ideal for further building purposes. So we have to make some adjustments with fill or drain commands for example.

![blender_to_minecraft_10](https://github.com/user-attachments/assets/69c51640-4912-4965-8881-2a2c98237fae)

![blender_to_minecraft_11](https://github.com/user-attachments/assets/c35948c3-a5e6-49ae-a26c-c9bbd356a379)

We will use the drain command. First we need to build a 'bounding box' of water around our terrain. Make a cuboid selection that completely encloses your terrain and then replace the air blocks with water.

`//replace air water`

![blender_to_minecraft_12](https://github.com/user-attachments/assets/c9e800b2-eeae-4366-9274-4d5acfee5280)

Now fly around above your terrain and use `//drain` with a suitable radius. In this case I used a radius of 100.

`//drain 100`

![blender_to_minecraft_13](https://github.com/user-attachments/assets/554cb303-0970-47e0-a67b-89d5195111b1)

 Repeat this step as long as the water above the terrain is completely gone. This step might take a while depending on the size of your project.

![blender_to_minecraft_14](https://github.com/user-attachments/assets/a9aa2fb4-dbd5-4e2f-bcc0-ffbe55007eef)

After this step we should have only water blocks left 'inside' the terrain structure, cause drain only removes  blocks connected to the starting position. You can check this in spectator mode.

Select your complete terrain area again (cuboid selection) and replace the water with the block type of your choice. Voilà!

As you might have guessed this works not only for terrain. You can apply this workflow to other kinds of meshes as well. Your imagination is the limit. Happy voxelizing!

This is just my current solution. Maybe there are easier ways out there. Combined commands, Voxelizers with flood fill,... ?! So, if you know any easier methods, besides `//br height`, then let me know.

Cheers!
