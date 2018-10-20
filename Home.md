Welcome to the Lab_shared_scripts wiki!

This is the place to document usage for all scripts you add to the Lab_shared_scripts project on Sherlock (/home/groups/schumer/shared_bin/Lab_shared_scripts). Please also specify dependencies/modules where relevant.

########################################################

`### transpose_nameout.pl`

`## usage:`

`perl transpose_nameout.pl infile`

`# outputs a transposed outfile named infile_transposed`

`### extract_bed_seqs.pl`

`## usage:`

`perl extract_bed_seqs.pl list_of_seqs.bed fasta_to_extract outfile_tag_name`

`# extracts sequences listed in bed file into an output fasta file named list_of_seqs.bed_tag_name`

`###  grep_list.pl`

`## usage:`

`perl grep_list.pl list_to_grep file_to_grep_from outfile_name use_grep_w_0_or_1`

`### getScaffLengthDist.pl/getScaffLengthDist_printsmallerthan.pl`

`## usage:`

`perl getScaffLengthDist.pl fasta_file min_contig_size print_contigs_greater_than_minsize_0_1`

`# outputs summary statistics such as N50 to the screen, contig lengths in a file called contig_sizes.xls, and optionally writes a file contigsmin_XX with contigs larger than [smaller than] the minimum size`

`### parsetsv_to_genotypes_Dec2017_v2.pl`

`## usage`

`perl parsetsv_to_genotypes_Dec2017_v2.pl ancestry-probs-par1.tsv  ancestry-probs-par2.tsv outfile_name`

`# outputs a "genotypes" file of hard-coded calls for each site (par1 coded as 0, par2 coded as 2, heterozygous coded as 1). Posterior probability cutoff is 0.9`

