## Overview

The main principle of tree pattern matching is to define an evolutionary scenario, and search it as a subtree in a phylogenetic tree collection. This scenario is called tree pattern, and is built using a simple tool and click interface (the toolbox is in figure 1).

![](https://raw.githubusercontent.com/SouthGreenPlatform/rap-green/gh-pages/images/menu_treepattern.png)

_**Figure 1 :**_
_Tool bar depends of the chosen databank. Tools are all available for DTL banks (reconciled with duplication, transfer and losses), and are minimum for not reconciled (NR) ones._

Every tool will be described throw examples, from the simplest pattern to more sophisticated ones. Some tools can have slightly different effects depending of which type is the explored databank (NR, DL or DTL).

## Simple pattern

![](https://raw.githubusercontent.com/SouthGreenPlatform/rap-green/gh-pages/images/simple_pattern.PNG)

_**Figure 2 :**_
_Simple pattern to search mouse/human gene pairs from strict primates/rodents clades. This pattern can be built even for unreconciled tree databanks. (A) is the simple correspondance from the pattern node to the result node in the phylogenetic tree. (B) the mouse side must contain only rodent sequences. (C) the human side must contain only primate sequences._

* Speciation/node tool: turns any leaf or node into a speciation or an untyped node for NR databanks.

* Taxon/cardinality tool: permits to allow or forbid some taxonomic group in a leaf or in a part of the tree. If nothing is annotated, anything is allowed.

![](https://raw.githubusercontent.com/SouthGreenPlatform/rap-green/gh-pages/images/taxa_menu.PNG)

_**Figure 3:**_
_When using taxon/cardinality tools, a popup appears allowing to choose constraints about taxonomic representation at a leaf or in a part of the tree. It is also possible to control a range for the number of sequences represented under a specific node._
