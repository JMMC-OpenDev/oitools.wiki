Setup
=====

1. _Download_ the last jar (`oitools-TRUNK.jar`) from release place <https://github.com/JMMC-OpenDev/OITools/releases/>

1. _Call_: 
*  type in shell:
java -cp _path_/_to_/oitools-TRUNK.jar fr.jmmc.oitools.OIFitsProcessor _&lt;parameters&gt;_

* HINT: you can define aliases as of:
```
alias oip="java -cp _path_/_to_/oitools-TRUNK.jar fr.jmmc.oitools.OIFitsProcessor"
alias oilist="oip list"
alias oiconvert="oip convert"
alias oimerge="oip merge"
```
_Parameters_ are: <command> <options>

Available _commands_ are:  `help`, `list`, `convert`, `merge`.

To get the command help, just type `oip`:
```
$ oip
--------------------------------------------------------------------------------------
Usage: fr.jmmc.oitools.OIFitsProcessor command -o <path_output_file> <file locations>
------------- Arguments help ---------------------------------------------------------
| Key          Value           Description                                           |
|------------------------------------------------------------------------------------|
| command      help           Show this help                                         |
| command      list           List content of several oifits files                   |
| command      list_baselines List baselines and triplets used by several oifits files      |
| command      dump           Dump the given oifits files                            |
| command      convert        Convert the given input file                           |
| command      merge          Merge several oifits files                             |
|------------------------------------------------------------------------------------|
| [-l] or [-log]              Enable logging (quiet by default)                      |
| [-c] or [-check]            Check output file before writing                       |
| [-separation] <value>       Separation in arcsec for the target matcher            |
| [-o] or [-output] <file_path> Complete path, absolute or relative, for output file |
| [-target] <value>           Filter result on given Target                          |
| [-insname] <value>          Filter result on given InsName                         |
| [-night] <value>            Filter result on given Night (integer)                 |
| [-baselines] <values>       Filter result on given Baselines or Triplets (comma-separated) |
| [-mjds] <values>            Filter result on given MJD ranges (comma-separated pairs) |
| [-wavelengths] <values>     Filter result on given wavelength ranges (comma-separated pairs) |
--------------------------------------------------------------------------------------
```

Usage
=====

For each _options_ can have different usage:


**list** input_file_location  [input_file_location …]

Display the unified content of input file(s) in CSV format (granules like OiDB)

**convert** -o  <output_file_path> input_file_location

Load the input file in memory and write directly to the output file. By this way some cleanup (keywords, columns) is done.

**merge** -o <output_file_path> input_file_location  [input_file_location …]

Merge multiple files with filter support, targets are gathered and merged into a single OI_TARGET table.

Only OI_WAVELENGTHS, OI_ARRAY and OI_CORR, corresponding to the selected data tables, will be stored in the output file. 

If same elements (same INSNAME or ARRNAME or CORRNAME) are found in different file, the name of the second is changed by adding an index as suffix, and associated data are modified to point on the new name IF the table is really different (raw binary content comparison).

Supported Filters:
* -target <value>

   Filter result on given Target, where <value> is a valid target UID (unique name)

* -insname <value>

   Filter result on given InsName, where <value> is a valid instrumentMode UID

* -night <value>

   Filter result on given Night (integer), like 57532 (rounded MJD value)

* -baselines <values>

   Filter result on given Baselines or Triplets (comma-separated), like 'A1-B1,C1-D2,A1-K0-G1'. Station order is important and must match those present in the OIFits files (for equivalent baselines or triplets, the first present baseline is considered as the reference value).

* -mjds <values>

   Filter result on given MJD ranges (comma-separated pairs), like '57396.231169,57396.23200' (min-max); multiple intervals are supported to extract data corresponding to the given MJD ranges, like '57396.231169,57396.23200,57397.1,57397.3'.

* -wavelengths <values>

   Filter result on given wavelength ranges (comma-separated pairs), like '2.1E-6,2.3E-6' (min-max); multiple intervals are supported to extract data corresponding to given wavelength ranges.


Samples:
```
java -cp ./oitools-TRUNK.jar fr.jmmc.oitools.OIFitsProcessor list fileToList.oifits
java -cp ./oitools-TRUNK.jar fr.jmmc.oitools.OIFitsProcessor convert -o convertedFile.oifits fileToConvert.oifits
java -cp ./oitools-TRUNK.jar fr.jmmc.oitools.OIFitsProcessor merge -o mergedFile.oifits file1.oifits file2.oifits
```

Note:
   * Use the following java option '-Dtarget.matcher.dist=...' to change the crossmatch radius (10 as by default) used to consider targets as the same global target; for example: ```java -Dtarget.matcher.dist=60.0 -cp ./oitools-TRUNK.jar fr.jmmc.oitools.OIFitsProcessor ...```
