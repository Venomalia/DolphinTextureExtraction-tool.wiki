# Commands
## Help
> For a list of all commands and their options.

Syntax: `help`

## Formats
> Displays all known formats.

Syntax: `formats`

## Extract
> Extracts all textures.

Syntax: `extract` `Input` `Output`[*](#notes) `Options`[*](#notes)

Input: Full path to the input directory.  
Output: Full path to the output directory.  
Options:
|Parameter|Description|
|---|---|
|`-m` `-mip`|Extract mipmaps.|
|`-r` `-raw`|Extracts images as raw files.|
|`-f` `-force`|Tries to extract textures from unknown file formats, may cause errors.|
|`-c` `-cleanup`|Uses the default folder cleanup.|
|`-c:n` `-cleanup:none`|Retains the original folder structure.|
|`-dmd` `-dolphinmipdetection`|Tries to Imitate dolphin mipmap detection.|
|`-t i` `-tasks i`|Sets the maximum number of concurrent tasks. `i` = integer that represents the maximum degree of parallelism.|

## Unpack
> Unpack all files from all archives.

Syntax: `unpack` `Input` `Output`[*](#notes) `Options`[*](#notes)

Input: Full path to the input directory.  
Output: Full path to the output directory.  

## Cut
> Splits all files into individual parts.

Syntax: `cut` `Input` `Output`[*](#notes) `Pattern`[*](#notes)

Input: Full path to the input directory.  
Output: Full path to the output directory.  
Pattern: specify one or more file identifiers.

# Notes
`*` optional parameter