Create the blocks here - http://blocklyduino.github.io/BlocklyDuinoFactory/

Follow the [wiki](https://github.com/STEM-C/ardublockly/wiki/Working-with-the-ArduBlockly-Library) to make changes and build the compressed files. 

replace the compressed files in [here](https://github.com/STEM-C/CaSMM/tree/develop/client/public/lib) with the newly built compressed files.

If the custom blocks use an external library, you need to download the library in the Compile in the [Dockerfile](https://github.com/STEM-C/CaSMM/tree/develop/compile/Dockerfile)

Then to add it to the interface you have to add it in the admin panel. You can do that by adding it as another block model and naming it whatever name you assigned the block in blocks_compressed.js. Make sure to assign it to the relevant block category, in strapi that's just a dropdown menu when creating or editing blocks.