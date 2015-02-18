# Parameters Overview


1. **k-mer size**: This is the number of bases in the primers to be searched. The defaults `min_size = 5
max_size = 12` were chosen for computational efficiency. Generally, very small primers (<5bp) are not specific and very large primers (>12bp) will have annealing temperatures that are too high and will bind everywhere during the run.


 minimum and maximum number of Create a project folder inside the virtual environment you set up before. I'll reference this project folder as as SWGA_FOLDER going forward (but you can, and should, name it something appropriate for your project!). 
  ```sh
  $ mkdir SWGA_FOLDER
  $ cd SWGA_FOLDER
  $ swga init
  ```
  The `init` command asks you for the location of your foreground and background genomes. You can drag and drop the FASTA files to the prompts if you're working on a desktop, or type the full path if you're working on a server. If the file doesn't exist at the path, or if it's not a valid FASTA file, `init` will exit.

  `init` makes a file called 'parameters.cfg' in your SWGA_FOLDER. Take the time to read through it and visit the [Parameters Overview](https://github.com/eclarke/swga/wiki/ParametersOverview) Page for an explanation of the purpose of each parameter. Each option is broken down by command. You can also specify each of these options when you actually call the command by using 
  ```
  $ swga <command> [--option_name]
  ```
  Finally, you can also change the option in the parameters.cfg file by either editing the file, or calling `swga setopts <command> <option> <new_value>`.