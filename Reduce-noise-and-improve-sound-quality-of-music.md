Many thanks to ipatix and Kurausukun. Without them, none of this would be possible.

Anyway, these changes will allow the game to have reduced noise and output sound at a higher base frequency.

In asm/m4a_1.s, replace everything in that file with the code in the link below:

[Mixer code](https://gist.github.com/ShinyDragonHunter/b65599431adfaefead614763bf1b9f92)

This is the code for the mixer.

In src/m4a_2.c, change the size of SoundMainRAM_Buffer to 
```c
0xC00
```
Again in src/m4a_2.c, add this line right below the line mentioned above:
```c
BSS_CODE ALIGNED(4) u32 hq_buffer_ptr[size] = {0};
```
With the aforementioned changes, it should look like this:
```c
BSS_CODE ALIGNED(4) char SoundMainRAM_Buffer[0xC00] = {0};
BSS_CODE ALIGNED(4) u32 hq_buffer_ptr[size] = {0};
```
With '[size]' being the size you're wanting. (TODO: List possible sizes)

Next, remove the following from common_syms/m4a_2.txt:
```
gSoundInfo
```
Add then the following to the end of sym_ewram.txt:
```
gSoundInfo:
    .space 0xFB0
```
That's the mixer stuff out of the way and if it was done correctly, the game shouldn't be producing as much quantization noise.

Next step changing base frequency.

In src/m4a_2.c, look for:
```c
    SoundInit(&gSoundInfo);
    MPlayExtender(gCgbChans);
    m4aSoundMode(SOUND_MODE_DA_BIT_8
               | SOUND_MODE_FREQ_13379
               | (12 << SOUND_MODE_MASVOL_SHIFT)
               | (5 << SOUND_MODE_MAXCHN_SHIFT));
```
For the sake of this tutorial, we'll be changing it to 36314Hz. So in that file, it would look like this:
```c
    SoundInit(&gSoundInfo);
    MPlayExtender(gCgbChans);
    m4aSoundMode(SOUND_MODE_DA_BIT_8
               | SOUND_MODE_FREQ_36314
               | (12 << SOUND_MODE_MASVOL_SHIFT)
               | (5 << SOUND_MODE_MAXCHN_SHIFT));
```
And I believe that's that. If everything was done correctly (or I didn't screw something up, the sound will sound A LOT better than before.

NOTE: The current code for the mixer has issues with reverb and this will be fixed at a later date. I will update the tutorial when we have the fix for that.