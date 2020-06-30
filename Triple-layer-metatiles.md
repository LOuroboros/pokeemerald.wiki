The vanilla game uses a rather weird way to make use of the 3 map layers of the game. In order to have full control over the 3 BG layers we can modify the game a bit.

## Prerequisites

 * Python >= 3.6
 * Porymap >= 4.3.0

## Vanilla Behavior

In the vanilla game we have the following possibilities for using the BG layers on the overworld:

 * Normal Mode (BGs 1 and 2)
 * Covered Mode (BGs 2 and 3)
 * Split Mode (BGs 1 and 3)

The following table shows some information about each layer when the player is on the overworld:

| BG Layer | BG Priority | Object Event Elevation | Content          |
|----------|-------------|------------------------|------------------|
| 0        | 0           | [13,14]                | User Interface   |
| 1        | 1           | [4,6,8,10,12]          | Top Map Layer    |
| 2        | 2           | [0,1,2,3,5,7,9,11,15]  | Medium Map Layer |
| 3        | 3           | []                     | Bottom Map Layer |

An NPC sprite will be rendered on top of a layer if its corresponding elevation (Also called Z Coordinate) is greater than the priority of the respective layer. This may sound confusing, so here's an example:

The player starts with a Z Coordinate of 0, meaning it will be covered by the Top Map Layer as well as the User Interface. Once the player transitions to an elevation of 4 it will be rendered above all the map layers but still below the User interface. Once the player transitions to an elevation of 13 it will be rendered even above the User interface.

This table may come in handy once you can actually work with all 3 layers.

## Editing the Game Code

The changes we need to make to the game's code are fairly simple. We need to modify `src/field_camera.c`.

### Basic functionality

The first function we tackle is `DrawMetatile` which is responsible for rendering the metatiles to VRAM. We overwrite the function with the following:

```C
static void DrawMetatile(s32 metatileLayerType, u16 *metatiles, u16 offset)
{
    if(metatileLayerType == 0xFF)
    {
        // A door metatile shall be drawn, we use covered behavior
        // Draw metatile's bottom layer to the bottom background layer.
        gBGTilemapBuffers3[offset] = metatiles[0];
        gBGTilemapBuffers3[offset + 1] = metatiles[1];
        gBGTilemapBuffers3[offset + 0x20] = metatiles[2];
        gBGTilemapBuffers3[offset + 0x21] = metatiles[3];

        // Draw metatile's top layer to the middle background layer.
        gBGTilemapBuffers1[offset] = metatiles[4];
        gBGTilemapBuffers1[offset + 1] = metatiles[5];
        gBGTilemapBuffers1[offset + 0x20] = metatiles[6];
        gBGTilemapBuffers1[offset + 0x21] = metatiles[7];

        // Draw transparent tiles to the top background layer.
        gBGTilemapBuffers2[offset] = 0;
        gBGTilemapBuffers2[offset + 1] = 0;
        gBGTilemapBuffers2[offset + 0x20] = 0;
        gBGTilemapBuffers2[offset + 0x21] = 0;
    }
    else
    {
        // Draw metatile's bottom layer to the bottom background layer.
        gBGTilemapBuffers3[offset] = metatiles[0];
        gBGTilemapBuffers3[offset + 1] = metatiles[1];
        gBGTilemapBuffers3[offset + 0x20] = metatiles[2];
        gBGTilemapBuffers3[offset + 0x21] = metatiles[3];

        // Draw metatile's middle layer to the middle background layer.
        gBGTilemapBuffers1[offset] = metatiles[4];
        gBGTilemapBuffers1[offset + 1] = metatiles[5];
        gBGTilemapBuffers1[offset + 0x20] = metatiles[6];
        gBGTilemapBuffers1[offset + 0x21] = metatiles[7];

        // Draw metatile's top layer to the top background layer, which covers object event sprites.
        gBGTilemapBuffers2[offset] = metatiles[8];
        gBGTilemapBuffers2[offset + 1] = metatiles[9];
        gBGTilemapBuffers2[offset + 0x20] = metatiles[10];
        gBGTilemapBuffers2[offset + 0x21] = metatiles[11];
    }
    
    ScheduleBgCopyTilemapToVram(1);
    ScheduleBgCopyTilemapToVram(2);
    ScheduleBgCopyTilemapToVram(3);
}
```
### Handle the extra Data

With 3 layers per metatile our data also grow, we need the game to handle 12 tile instances per metatile instead of 8 in the vanilla game. To do so we make the following change in `DrawMetatileAt`:

```diff
- DrawMetatile(MapGridGetMetatileLayerTypeAt(x, y), metatiles + metatileId * 8, offset);
+ DrawMetatile(MapGridGetMetatileLayerTypeAt(x, y), metatiles + metatileId * 12, offset);
```

### Fixing Doors

With the state as is doors will break. Drawing doors also causes a call to `DrawMetatile` but the supplied array that contains the door animation tiles is too small for our new triple layer system. To mitigate this we already made an exception in `DrawMetatile` (See above) and need to change `DrawDoorMetatileAt` accordingly:

```diff
- DrawMetatile(1, arr, offset);
+ DrawMetatile(0xFF, arr, offset);
```

This causes the game to use the normal rendering behavior when using handling door animations.

## Updating existing tilesets

As mentioned previously this method requires us 4 additional tilemap entries for each metatile. The normal tileset data does not contain that data and at this stage your game will just look corrupted. Luckily we can just run a simple python script to migrate old tilesets. It can be found here: https://gist.github.com/SBird1337/ccfa47b5ef41c454b637735d4574592a

Once downloaded you run it using `python3`. It expects the path to your `data/tilesets` directory as `tsroot`. You can run it like this:
```
python3 triple_layer_converter.py --tsroot <path/to/pokeemerald/data/tilesets>
```
So for example if my instance of `pokeemerald` is in `/home/hacker/pokeemerald` I would run
```
python3 triple_layer_converter.py --tsroot /home/hacker/pokeemerald/data/tilesets
```

The script will yield `[OK]` for each successfully converted tileset.

## Using Porymap

Luckily `porymap` supports this new system both visually and functionally. If you are using porymap you have to a flag in the `porymap.project.cfg` file which is located in your `pokeemerald` directory if you have used porymap before. Set the following flag:
```
enable_triple_layer_metatiles=1
```

That's about it, you can now use porymap with Triple Layer support. Note that in the tileset editor a third layer appears and the Layer Type property disappears (It is not needed anymore)
