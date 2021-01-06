The credits for this tutorial belong to **[DizzyEggg](https://github.com/dizzyeggg)**.

In both, Pokémon FireRed/LeafGreen and Pokémon Emerald, Game Freak modified the `WaitForVBlank` function present in Pokémon Ruby/Sapphire.

`WaitForVBlank` is used for what is called [vsyncing](https://www.coranac.com/tonc/text/video.htm#sec-vsync1). In short, VBlank is a short period of time in between each refresh of the screen, and it is used to keep the game processes in sync with the GBA's screen.

In Emerald, Gamefreak used a `while` loop that kept on checking for VBlank over and over again. However, this approach is very wasteful. The `while` loop is not doing anything, so all it does is waste CPU cycles, and burning CPU cycles like this burns battery power.

The correct way to vsync is to use a [software interrupt/BIOS call](https://www.coranac.com/tonc/text/swi.htm#sec-vsync2). In short, we put the CPU in low power mode while we wait for the next VBlank, and on the next VBlank the CPU comes back to life.

The easiest way to do so, is by copying and pasting the function directly from Ruby and Sapphire, which means modifying the function like this:

```diff
static void WaitForVBlank(void)
{
    gMain.intrCheck &= ~INTR_FLAG_VBLANK;
-   while (!(gMain.intrCheck & INTR_FLAG_VBLANK))
-       ;
+   VBlankIntrWait();
}
```

Alternatively, we can do what the `VBlankIntrWait` function does in a more direct manner, which is unnoticeably faster.

```diff
static void WaitForVBlank(void)
{
    gMain.intrCheck &= ~INTR_FLAG_VBLANK;
-   while (!(gMain.intrCheck & INTR_FLAG_VBLANK))
-       ;
+   asm("swi 0x5");
}
```

Save, build a ROM, and so the game will utilize the full power of the GBA's CPU in order to draw things on screen. The easiest way to notice this is while running the game on a GBA emulator with a FastForward feature implemented, where implementing this fix will give you a 100-150% increase in speed.