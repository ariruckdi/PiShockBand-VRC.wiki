### Setting up the basics
First we have to add the PiShock parameters to your expressions menu. To do this, open your avatar project with Unity and import the "PiShockUnity.unitypackage". In your project you will now find a folder called Imports which contains the PiShockBand folder. Go to the Examples folder in there, there you will find PiBandParameters.asset. Add all parameters in this file to your avatars parameter file.

Parameters to add:

![grafik](https://user-images.githubusercontent.com/130049243/230357895-cfbc230e-52fb-44be-b6c7-5cd757cdef71.png)

Then add the following menu entry to your expressions menu:

![grafik](https://user-images.githubusercontent.com/130049243/230360297-cb44e4c1-0c90-48d3-b590-ef40358c9a82.png)

You will find the correct sub menu to use under PiShockBand/Menu. Sending shocks from the menu should now work as intended.

### Setting up the wristband
Add the prefab found under PiShockBand/Prefabs/Watch to the root of your avatar. Like this:

![grafik](https://user-images.githubusercontent.com/130049243/230364662-8ea453b1-96aa-4d1b-a0c7-d7f65204f6df.png)

Then scale, move and rotate the root of the prefab until it sits on your avatar in a way you like. Once you have it set up nicely, add the Unity Component "Parent Constraint" to it, add the Transform of the bone you want the wristband to move with to "Sources" and click "Activate". This is how it should look:

![grafik](https://user-images.githubusercontent.com/130049243/230361764-7670c06c-6a9f-4ad7-b3f2-09cd21634aed.png)

Afterward you have to add all the layers (except the empty base layer) and parameters from the example animator under PiShockBand/Examples to the FX animator of your avatar. You can create the layers, set their weight to one and then copy the layer contents from the example animator. You also might be able to merge them with some tool, but I never tried that.

Animator parameters:

![grafik](https://user-images.githubusercontent.com/130049243/230365053-a17585f0-b9ed-4660-aca2-be623ff8cb3a.png)


Animator layers:

![grafik](https://user-images.githubusercontent.com/130049243/230365142-409898f2-f89f-4061-b956-8204b8330664.png)


These animations are only required to make the wrist band display work, everything else should work without them.