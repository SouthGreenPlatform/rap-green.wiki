RapGreen is a very versatile Java package, to manipulate et annotate phylogenetic trees. The main usage of this package remains to reconcile phylogenetic trees with the corresponding species tree.

First of all, download the whole package in your working directory:

`git clone https://github.com/SouthGreenPlatform/rap-green.git`

## Step 1: compile the RapGreen reconciliation facilities 

In order to get correct executable file(s), you must:

* Compile the RapGreen java package (mostly tested in Java 8, but compatible with newer of older versions):

`cd rap-green`

`javac rapgreen/*.java`

* Or you can choose to directly use the 
`bin/RapGreen.jar`
executable archive file if you have the same JDK version used to compile this available version, which is JDK8.

## Step 2: format your input files 

## Step 3: execute the RapGreen software on your data

* If you compiled your own version, use this command line:

    `java -cp /[...]/rap-green rapgreen/RapGreen -g my_gene_tree.nwk -s my_species_tree.nwk -nhx annotated_output_genetree.nwk &`

* And if you use the .jar provided file:

    `nohup java -jar /[...]/RecDaemon.jar -standard myDatabase my_species_tree.nwk my_phylo_tree_collection.nwk &`

    Please replace the
    `[...]`
    by the corresponding path, depending your working directories. The option
 `-xmxXXXXm`
    should be added with "XXXX" replaced by a nimber of MO for the RAM. If your tree collection is big (several ten of thousands), 8000MO or 16000MO could be required.