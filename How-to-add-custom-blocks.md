**This is still under construction, for now the tutorial is just a copied message from slack**


Hey everyone, worked on the custom block stuff and wanted to get this info out there:
Create the blocks here - http://blocklyduino.github.io/BlocklyDuinoFactory/

It lets you use the Arduino generator to generate the Arduino code to insert. With that you then insert the definition code into "client/public/lib/blocks_compressed.js" and the generator code into "client/public/lib/blocks_compressed.js".
If you also want to add the definition for javascript then you'll have to make the same block in the normal blockly tools editor and then copy the JavaScript generator definition into the javascript_compressed.js file. That's here if you wanted the link again - https://blockly-demo.appspot.com/static/demos/blockfactory/index.html (edited) 


Then to add it to the interface you have to add it in the admin panel. You can do that by adding it as a another block model and naming it whatever name you assigned the block in blocks_compressed.js. Make sure to assign it to the relevant block category, in strapi that's just a dropdown menu when creating or editing blocks.