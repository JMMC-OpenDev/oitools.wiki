merge -o <output_file_path> input_file_location  [input_file_location …]
	Input files have to be about one target, the same for all.
	All Instruments and Arrays will be store in the output file. If same elements (same INSNAME or ARRNAME) are found in different file, the name of the second is changed by adding an index as suffix, and associated data are modified  to point on the new name.

convert -o  <output_file_path> input_file_location
	Load the input file in OITools object and write these object into output file. By this way a cleaning of the file is done.

list input_file_location  [input_file_location …]
	Display content of input file(s) in xml format
