

## Usage

Custom capes are contained in zip file called cape packs. To use a custom cape, it must be contained in a valid cape pack inside the cosmetics folder. The cosmetics folder can be found inside the .minecraft folder.

## Zip structure
Inside the cape pack there should be a json file named manifest.json. Inside the manifest you can specify cape data using the json array "capes".

The properties that must be specified are

- path : the path to the cape texture in the zip (String)
- animated : weather the cape is animated or not (Boolean)
- frame_delay : the tick delay in between swapping frames on the cape (Integer)
- identifier : the capes identifier (String)
- creator : the capes creator (String)

### Texture structure

Texture should be structured like standard minecraft capes, with each cape frame being to the right of the previous. An example of this can be found [here](https://github.com/Intro-Dev/Osmium/blob/fabric/1.17.x/src/main/resources/assets/osmium/textures/cape/osmium_logo_cape.png).