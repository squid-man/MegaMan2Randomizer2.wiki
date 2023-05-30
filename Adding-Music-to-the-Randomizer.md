The randomizer supports two music formats.

The Capcom 2 format is the native format of Capcom games between Section-Z (1987) and Code Name: Viper (1990). It is relatively lightweight in terms of CPU usage but lacks many of the more advanced features used by other formats. While the format is understood, no composition software has ever been developed, and tracks must be laboriously written by hand in a hex editor or assembler. As the native format of the games, a wealth of existing C2 music exists in Mega Man, Mega Man 2, and other C2 games and their hacks.

FamiTracker modules are supported through mm2ft. FT is a far more powerful format with a full feature set and widely used editor that is the de facto standard for NES chiptune music composition in America and Europe. FT music can be easily composed based on the [tracker module](https://en.wikipedia.org/wiki/Music_tracker) paradigm and is very flexible, though it uses significantly more CPU power than the C2 format, which increases the likelihood of lag. A large amount of pre-existing music is available in this format, though without any kind of central repository finding that music can take effort. It is also a convenient lingua franca format to convert game music from different sound engines into so that it may be used in games supporting the FT format.

# Common Information

The SoundTrackConfiguration.xml file, which stores the randomizer's list of C2 tracks, and the FtSoundTrackConfiguration.xml file, which stores FT tracks, share significant similarities.

- The `Enabled` element specifies whether the track should be used by the randomizer or ignored. Optional in the FT file and defaults to true.
- The `Title` element is a human-readable title for the track that should specify the track's origin and identify it so that a human can understand which track the data is. While not mandatory, the conventional format for titles is `Game/Hack Name - Track Name`; with covers, the convention is `Covering Game/Hack Name - Name in That Game/Hack (Original Source - Original Name)`. E.g. `Rockman Unprecedented - Air Man (Dragon Slayer The Legend of Heroes II - Depths of the Earth Cave)`.
- The `StartAddress` specifies in hex the original address of the start of the track data in the form it was extracted from, e.g. the track's location in the ROM's music bank. This is necessary because both C2 and FT tracks contain raw pointers that must be changed when the randomizer imports them to a different address. As FT usually exports BINs with a start address of 0, that is the default and the element is optional for FT tracks.
- The `TrackData` element contains the binary track data in hexadecimal form.

# Capcom 2 Tracks

TODO

# Adding FamiTracker Tracks

mm2ft uses the [bhop](https://github.com/zeta0134/bhop) open-source implementation of FT, which does not yet support the full set of FT features. As the list of FT features is constantly expanding, it's more accurate to list the features supported by the randomizer:
- The note, instrument, volume, and effects columns are supported
- Only notes, note cut, and note release are supported (not, e.g., the echo buffer)
- Instruments support volume, arpeggio, pitch, and mode envelopes
- Only linear period mode is supported for pitch envelopes and effects (not linear pitch)
- DPCM is not currently supported in the randomizer but is supported in mm2ft and may in some form be supported in the future
- The following effects are supported: 0 (arpeggio), 1/2 (pitch slide), 3 (portamento), 4 (vibrato), 7 (tremolo), A (volume slide), B (go to order), C (halt), D (go to row in next order), F (speed/tempo), G (note delay), P (fine pitch), Q/R (note slide), S (delayed cut), V (mode)
- Pitch effects such as slide and vibrato are not yet supported on the noise channel. This can be worked around by using pitch/arpeggio envelopes instead.
- Each FTM may be up to 8 KB in BIN format (this is the format exported in bytecode, not the FTM file itself, which is typically much larger). While this size is quite luxurious for a single song, it can be restrictive with tracks that were automatically converted from NSF using a tool, as these conversions are generally very primitive and much larger than the same song composed by hand.
- Multitrack FTMs are supported, but the randomizer imports them whole and the entire file must fit in 8 KB

Provided the module conforms to these limitations, adding FT tracks to the randomizer is quite simple. Two things are necessary:
- [Dn-FamiTracker](https://github.com/Dn-Programming-Core-Management/Dn-FamiTracker), as that is the dialect that bhop uses.
- A file to hex converter such as [Binary File Hex String Converter](https://www.lddgo.net/en/convert/filehex)

The process is as follows:
1. [Prepare the tracks](#preparing-the-tracks)
2. [Export the tracks](#export-the-tracks)
3. [Convert the tracks to hex](#convert-the-tracks-to-hex)
4. [Add the tracks to the XML file](#add-the-tracks-to-the-xml-file)
5. [Test the tracks](#test-the-tracks)

## Preparing the Tracks

This consists of ensuring that the tracks in question fit the aforementioned limitations and do not use any unsupported features. Some common things to check include (but aren't limited to):
- Only the square, triangle, and noise channels are used, and no DPCM or expansion chips (`Module Properties`)
- Only use linear period mode (`Module Properties`)
- No unsupported effects
- Convert hi-pitch envelopes to pitch envelopes (`Instrument Editor`). 16 hi-pitch units = 1 pitch unit.
- Ensure the exported BIN file is 8192 bytes or less. Multitrack modules can be split up to reduce their size if necessary.
- Tracks are terminated properly. bhop implicitly loops tracks that are not ended with Cxx commands, but there may be some bugs with such looping. Until they're fixed, tracks should end with either Cxx (stop) for non-looping tracks or Bxx (jump) for looping tracks. Note that Bxx takes effect *after* the row plays, while Cxx takes effect *before* the row plays (unlike earlier versions of FT).

One issue is of particular note. Mega Man 2 uses the square 2 channel more than any other for sound effects, and any notes playing on SFX channels will drop out while the SFX plays. But FTMs obviously cannot take this into account during composition. In preparing the tracks, they should be tested by muting one square channel then the other. Whichever channel sounds less bad when muted (usually this will be the channel *not* containing the main melody) should be square 2. If this is not the case, note this, and the `SwapSquareChans` option can be used on these tracks when adding them to the XML file.

## Export the Tracks

With the module open:
1. `File`->`Create NSF...`
2. Set `Type of file` to `BIN - Raw music data`
3. Click `Export`
4. Select a music BIN filename and, if asked, a samples BIN filename (FT may naively ask this even if the track does not use DPCM)
4. Check the `Progress` display to ensure the export succeeded. This is also where the BIN (`Music data`) size will be shown. If a DPCM size is listed (this may happen even for modules without DPCM), ensure it is 0.

## Convert the Tracks to Hex

Can be done in numerous ways. One simple option is [Binary File Hex String Converter](https://www.lddgo.net/en/convert/filehex).

## Add the Tracks to the XML File

Open the `<randomizer base directory>/MM2RandoLib/Resources/FtSoundTrackConfiguration.xml` file in a text editor. The comments at the top explain the basic structure, and existing entries can be referred to as examples. A useful example is the `Arumana no Kiseki Part 1` module (file data not shown):
```xml
        <Module>
            <Title>Arumana no Kiseki Part 1</Title>
            <Author>BioMechanicalDude (Kinuyo Yamashita)</Author>
            <Songs>
                <Song>
                    <Number>1</Number>
                    <Title>Levels 1, 4, and 6</Title>
                </Song>
                <Song>
                    <Number>2</Number>
                    <Title>Levels 2 and 3</Title>
                </Song>
            </Songs>
            <TrackData>...</TrackData>
        </Module>
```

This was split into 2 modules as the original version exceeded 8 KB, and several tracks are not currently used in the randomizer (e.g. track 0 in this case). For modules with only 1 song, the Songs section can be entirely omitted. Note that track numbers are 0-based, while FT displays song numbers in the `Songs` list as 1-based, so you will need to subtract 1 from the number displayed there (*but FT uses 0-based numbering in the export dialog*). For modules whose author is known, credit should be given as this information does not exist in the BIN data; if not known the `Author` element should be omitted.

The `Enabled`, `Uses`, and `SwapSquareChans` elements can be on the `Module` and/or `Song`. If applied to the module, it serves as the default for tracks in that module that lack their own setting. If neither a `Song` nor its `Module` specify one of these settings, the setting's global default will be used, e.g. `true` for `Enabled`.

### Uses

Tracks can be restricted to only certain uses within the randomizer, e.g. the intro music or bosses. This is coincidentally illustrated by `Arumana no Kiseki Part 2`:
```xml
        <Module>
            <Title>Arumana no Kiseki Part 2</Title>
            <Author>BioMechanicalDude (Kinuyo Yamashita)</Author>
            <Songs>
                <Song>
                    <Number>1</Number>
                    <Title>Boss</Title>
                    <Uses><Usage>Boss</Usage></Uses>
                </Song>
            </Songs>
            <TrackData>...</TrackData>
        </Module>
```

By global default, tracks will be used in stages and the credits.

### SwapSquareChans

For tracks that have their most important content on square 2, the `SwapSquareChans` option can be used to automatically swap channels when the track is imported into the ROM. E.g.:

```xml
        <Module>
            <Title>Zeliard - World of Darkness</Title>
            <Author>Lan Sukasa</Author>
            <SwapSquareChans>true</SwapSquareChans>
            <TrackData>...</TrackData>
        </Module>
```

The global default is `false`.

## Test the Tracks

Finally, the tracks must be tested to ensure they work properly with bhop. The [makeftnsf](https://github.com/TheRealQuantam/makeftnsf) utility is used for this purpose. Either clone the repository or download the release, not `Download ZIP` (nor the source code for the release), as GitHub does not include submodules (bhop in this case) with its source code packages.

When makeftnsf.py is run with the FtSoundTrackConfiguration.xml file in the same directory, it will create NSF and NSFe files that can be played. These play the tracks in bhop and should sound identical to how they will play in-game. NSFe files include track titles and authors, but may not be compatible with all players.

If all of the tracks play correctly, they can be committed and submitted to the main branch.
