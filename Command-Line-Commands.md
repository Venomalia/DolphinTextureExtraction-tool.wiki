## Help
> For a list of all commands and their options.

**Syntax**: `help`

## Formats
> Displays all known formats.

**Syntax**: `formats`

## Extract
> Extracts all textures as png files and calculates the dolphin textures hash.

**Syntax**: `extract` `Input` `Output`[*](#notes) `Options`[*](#notes)

**Input**: Full path to the input directory.  
**Output**: Full path to the output directory, if not specified, a new folder will be created.
**Options**:
|Parameter|Description|
|---|---|
|`-m` `-mip`|Extracts mipmaps as a separate png file.|
|`-r` `-raw`|Extracts images as raw files.|
|`-f` `-force`|Tries to extract textures from unknown file formats, may cause errors.|
|`-c` `-cleanup`|Uses the default folder cleanup.|
|`-c:n` `-cleanup:none`|Retains the original folder structure.|
|`-p:n` `-progress:none`|outputs only important events in the console.|
|`-p:b` `-progress:bar`|shows the progress as a progress bar in the console.|
|`-p:l` `-progress:list`|outputs the extracted textures as a list in the console.|
|`-dmd` `-dolphinmipdetection`|Tries to Imitate dolphin mipmap [detection](https://github.com/dolphin-emu/dolphin/pull/9737).|
|`-t i` `-tasks i`|Sets the maximum number of concurrent tasks. `i` = integer that represents the maximum degree of parallelism. (default 4)|

## Unpack
> Unpacks all files from all archives.

**Syntax**: `unpack` `Input` `Output`[*](#notes)

**Input**: Full path to the input directory.  
**Output**: Full path to the output directory, if not specified, a new folder will be created.

## Cut
> Splits all files into their parts based on their file identifier (Magic number).

**Syntax**: `cut` `Input` `Output`[*](#notes) `Pattern`[*](#notes)

**Input**: Full path to the input directory.  
**Output**: Full path to the output directory, if not specified, a new folder will be created.  
**Pattern**: one or more file identifiers as string, if not specified a list of typical file identifiers is used.

**example**: `cut "C:\Game" "TEST" "RARC" "bres"`
> searches all files in "C:\Game" for the file identifiers "TEST", "RARC" and "bres" and separates each entry into a separate file.
# Notes
`*` optional parameter