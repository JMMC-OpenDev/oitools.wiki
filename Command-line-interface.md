**Launch**:

_load_ jar from place <https://github.com/JMMC-OpenDev/OITools/releases/tag/v2018.05.28>

_Call_: go to the folder of the downloaded jar, then type in shell:
java -cp ./oitools-TRUNK.jar fr.jmmc.oitools.OIFitsProcessor <parameters>


_Parameters_ are: <command> <options>

Available _commands_ are:  `list`, `convert`, `merge`.

For each _options_ can have different usage:


**list** input_file_location  [input_file_location …]

Display content of input file(s) in xml format

**convert** -o  <output_file_path> input_file_location

Load the input file in OITools object and write these object into output file. By this way a cleaning of the file is done.

**merge** -o <output_file_path> input_file_location  [input_file_location …]

Input files have to be about one target, the same for all.
All Instruments and Arrays will be store in the output file. If same elements (same INSNAME or ARRNAME) are found in different file, the name of the second is changed by adding an index as suffix, and associated data are modified  to point on the new name.


samples:

    java -cp ./oitools-TRUNK.jar fr.jmmc.oitools.OIFitsProcessor list fileToList.oifits
    java -cp ./oitools-TRUNK.jar fr.jmmc.oitools.OIFitsProcessor convert -o convertedFile.oifits fileToConvert.oifits
    java -cp ./oitools-TRUNK.jar fr.jmmc.oitools.OIFitsProcessor merge -o mergedFile.oifits file1.oifits file2.oifits

