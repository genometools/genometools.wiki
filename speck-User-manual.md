# The speck annotation checker - A user manual
Sascha Steinbiss <<ss34@sanger.ac.uk>>

## Purpose of the software

The `speck` software is a tool for **semantic, automated, Rspec-Like annotation checking** meant to complement existing syntax validators for genomic annotations given in GFF3 format. Such validators check for the correctness of a given input w.r.t. the [GFF3 specification](http://www.sequenceontology.org/gff3.shtml). This also includes ensuring that parent-child connections are valid according to the Sequence Ontology (SO), i.e. making sure that they reflect existing SO _part_of_ relationships.  However, the GFF3 spec is designed to be generic on purpose and does not enforce any further semantic constraints, for instance...

- ...adherence to custom in-house annotation guidelines, e.g. 
  - nomenclature (ID formats, naming schemes)
  - how to model functional annotation (attributes in the mRNA? separate polypeptide feature?)
  - internal consistency of project-specific attributes
- ...biological meaning
  - internal or missing stop codons in CDS
  - genes overlapping each other, gaps etc.
  - if a transcript `is_a` mRNA, it should have a CDS child
  - correct order of transmembrane region features
  - unlikely or invalid coordinates (e.g. child coordinates outside of parent coordinates)
  
Violations of such conditions -- while correct in some cases -- are likely caused by errors during data curation or conversion, and will not be caught by a purely syntactic GFF3 checker. 

The `speck` tool allows to describe arbitrary aspects of an annotation expected to be true, and checks whether a given GFF3 input satisfies these expectations. Aspects are defined using a straightforward domain-specific language (DSL) based on [Lua](http://www.lua.org). As such, it is not purely declarative but rather allows complex, program-like descriptions with a high degree of expressiveness and flexibility. They eliminate the need for a potentially overgeneralizing 'one size fits all' set of constraints as rules can be tailored specifically to fit a given species and annotation and its characteristics. 

The checking engine, given a specification, annotation and sequence (if required) outputs a report very similar to the one created by [Rspec](http://rspec.info):

```
$ gt speck -specfile testdata/testspec.lua -seqfile LmjF_v6.1_all_20131105.fa -matchdescstart Lmajor.gff3.gz
According to the specification in testdata/testspec.lua,

a gene feature
  - contains all child features within its coordinates (9284 successes)
  - does not overlap an unrelated feature (9284 runtime errors)
  - adheres to a ID naming scheme, if coding (9284 successes)
  - contains a transcript (9284 successes)
  - is not suspiciously short (>30nt) (9284 successes)
  - does not span a contig separator sequence (100 Ns) (9284 successes)
a mRNA feature
  - has CDS ending on a stop codon (8307 successes)
  - has CDS with no internal stop codons (8305 successes, 2 failures)
  - has a coding sequence (8307 successes)
a polypeptide feature
  - has a product name associated with it (8399 successes, 1 failure)
  - is unique in its Derives_from (8400 successes)
a region node
  - has sequence IDs starting with organism shorthand (36 successes)
  - starts at coordinate 1 (36 successes)
a comment node
  - is not longer than 80 characters (36 successes)
a sequence node
  - has descriptions starting with organism shorthand (36 successes)
  - is not empty (36 successes)

Traversed 17888 CCs (3 feature types), checked 132976 nodes for 16 aspects.
Finished in 5.044981 s.
```
This manual describes the use of the tool and how the DSL can be used to model annotation constraints.

## The 'gt speck' tool

The `speck` software is implemented as a part of the _GenomeTools_ genome analysis toolkit (version 1.5.3 or later). As such, it is called using the `gt` executable which runs all _GenomeTools_ components.

### Usage
```
$ gt speck -specfile <specfile.lua> [options] [GFF3_file …]

```
If no GFF3 files are given after the options, (uncompressed) input is read from standard input.
The following options are supported:

 - `-colored` [yes|no]

    show colored output (default: yes)

 - `-allexpects` [yes|no]

    show results counted by evaluated expectations instead of by nodes (default: no)

 - `-provideindex` [yes|no]

    provide feature index in specfile namespace (requires _O(n)_ memory for _n_ input features) (default: no)

 - `-sort` [yes|no]

    sort input before checking (requires _O(n)_ memory for _n_ input features) (default: no)

 - `-failhard` [yes|no]

    stop processing and report runtime errors instead of recording them in the results (default: no)

 - `-v` [yes|no]

    be verbose (default: no)
    
    Adding the `-v` option to the `gt speck` call will add extra output for each offending feature, including its source file and line number, as well as the details (location, error message) of the unmet expectations.

 - `-seqfile `[filename]

    set the sequence file from which to take the sequences (default: undefined)

 - `-encseq` [filename]

    set the encoded sequence indexname from which to take the sequences (default: undefined)

 - `-seqfiles`

    set the sequence files from which to extract the features; use `--` to terminate the list of sequence files

 - `-matchdesc` [yes|no]

    search the sequence descriptions from the input files for the desired sequence IDs (in GFF3), reporting the first match (default: no)

 - `-matchdescstart` [yes|no]

    exactly match the sequence descriptions from the input files for the desired sequence IDs (in GFF3) from the beginning to the first whitespace (default: no)

 - `-usedesc` [yes|no]

    use sequence descriptions to map the sequence IDs (in GFF3) to actual sequence entries. If a description contains a sequence range (e.g., `III:1000001..2000000`), the first part is used as sequence ID (`III`) and the first range position as offset (`1000001`) (default: no)

 - `-regionmapping` [string]

    set file containing sequence-region to sequence file mapping (default: undefined)

 - `-output` [html|json|text|statsonly]

    choose output format (HTML, JSON or text) (default: text)

 - `-typecheck` [so|sofa|...]

    use an ontology given in an OBO file to validate parent-child
    relationships.
    If no argument is given, the sofa.obo file from the
    `gtdata/obo_files` directory is used.
    If an argument is given, it is used as an OBO filename.
    In the case that such a file does not exist '.obo' is added to
    the argument and loading the resulting filename from the
    `gtdata/obo_files` directory is attempted. (default: full SO)

 - `-o` [filename]

    redirect output to specified file (default: undefined)

 - `-gzip` [yes|no]

    write gzip compressed output file (default: no)

 - `-bzip2` [yes|no]

    write bzip2 compressed output file (default: no)

 - `-force` [yes|no]

    force writing to output file (default: no)

 - `-help`

    display help and exit


### Input formats

Genome annotations must be given in [valid GFF3 format](http://www.sequenceontology.org/gff3.shtml). Note that the GFF3 parser used by _GenomeTools_ is rather strict but tries to detect and correct common issues (like missing `##sequence-region` lines, incorrect phases, etc.) automatically. Details of corrected problems, including their input file and line number, are recorded and available for review later (use the `-v` option). Reading the input file will stop with an error message if an unrecoverable parsing error is encountered. Typically these are errors which would result in invalid or ambiguous annotation graphs, such as duplicate IDs or missing parent nodes.

In general, it is a good idea to prepare a given GFF file by sorting and cleaning it up first using the general _GenomeTools_ GFF handling machinery:

```
$ gt gff3 -sort -tidy -retainids input.gff3 > out.gff3
```
All _GenomeTools_ tools accepting GFF3 input also support gzip or bzip2 compressed input files. These need to have the appropriate `.gz` or `.bz2` suffixes to be detected as such.

Sequences (as given using the `-seqfile`, `-seqfiles` or `-regionmapping` parameters) are accepted in FASTA, EMBL or GenBank format. Indexed and compressed copies of the sequence files will be created and placed alongside the original sequences when they are first accessed. This happens transparently, i.e. there is not a separate step required to be done by the user.

Inline sequences (`##FASTA` directive) in GFF3 files are not supported, separate files with sequences are needed. However, a GFF3 file with inline sequences can be split into separate annotation and sequence files using:
```
$ GT_RETAINIDS=yes gt inlineseq_split -seqfile myfile.fasta -gff3file myfile.noseq.gff3 myfile.gff3
```
which would split `myfile.gff3` with inline sequences into two files:

- `myfile.fasta` containing only the sequences and 
- `myfile.noseq.gff3` containing only the annotation. 

The `GT_RETAINIDS=yes` makes sure that the original feature IDs in the input file are left untouched (as this is what many people want).

## Authoring specifications

This section describes how the DSL is used to write specifications. In general, a specification is a text file which uses a simple and straightforward syntax to define conditions which must be true in specific situations, given an annotation of a given type. This text file is interpreted by the `speck` checking engine, which executes the code given in the specification when an annotation item of this type is encountered in the input. To understand how annotations are represented internally, we need to consider the notion of annotation graphs.

### Annotation graphs

Genomic annotations can be modeled as graphs, where nodes represent features and edges represent _part_of_ relationships between the nodes. The nodes are tagged with a type, which is a term from the Sequence Ontology. That is, they are _instances_ of SO terms. They can also contain more information like the feature's genomic location and arbitrary key-value pairs in the form of _attributes_. See the [SO paper](http://genomebiology.com/content/6/5/R44) for more information about the concept.

In the _GenomeTools_ annotation representation, such nodes (that directly map to individual features on a genome) are called _feature nodes_. They can form parent-child relationships between each other and are the most common in annotation files. In addition, _region nodes_ (which represent genomic sequences, e.g. chromosomes and scaffolds) and _meta nodes_ (which contain metadata) are modeled in this representation. They correspond to `##sequence-region` and other meta lines in GFF3 files prefixed by `##`. Finally, there are _sequence nodes_ which represent inline sequences (sequences distributed within the annotation, instead of in a separate file).

Structured genomic features such as genes form connected components (CC) in the annotation graph, consisting of the _root feature_ (which lacks a parent) and their subcomponents. CCs can be handled by referencing their root nodes and -- if required -- traversing the subcomponents using standard graph traversal strategies (e.g. depth-first etc.). The _GenomeTools_ software library (see [paper](http://www.computer.org/csdl/trans/tb/2013/03/ttb2013030645-abs.html)) provides a efficient software solution to access (and manipulate) these CCs one after another. This representation serves as the fundamental means of access to the annotation and its structure. See the API documentation later in this manual for more detailed information about how this access works.

### Defining aspects

In the context of this software, an _aspect_ is a specific property of a piece of typed genomic annotation which can be expressed using a set of certain _expectations_ that need to be true to consider the aspect to be satisfied. Aspects are described with a string which is typically formulated as an answer to the question "How would you describe a _X_?" where _X_ is a type of annotation. Whole specifications then are nothing more than collections of aspects specified for various types of annotations.

For example, one might ask:

- How would you describe a feature of type _gene_?

and then give an aspect as an answer like the following (a very simple one):

- "It contains at least one transcript."

Obviously, if this is true one would expect a child node of a transcript type in the subgraph reachable from the node representing the gene. 

In a specification file, this would be represented as:

```lua
describe.feature("gene", function(gene)
  it("contains at least one transcript", function()
    expect(gene:has_child_of_supertype("transcript")).should_be(true)
  end)
end)
```

Let's have a closer look at this definition. The outer environment
```lua
describe.feature("gene", function(gene)
...
end)
```

defines what nodes should be checked for this aspect. `describe.feature` denotes that we are looking at feature nodes here, and the string `"gene"` specifies the SO term [SO:0000704 (gene)](http://www.sequenceontology.org/browser/current_svn/term/SO:0000704) for instances of which aspects are about to to be defined. The `describe.feature` here is a function call which is given an anonymous function as a second parameter. This function contains the aspect definitions to be checked. As a parameter, it is given a variable name used to identify the feature to be checked, `gene` in this case.

The next environment
```lua
it("contains at least one transcript", function()
...
end)
```

defines a single aspect, easily identifiable by the leading `it`. It is idiomatic to word the aspect description in a way such that it finishes the answer started by this "it" given in the function call. The aspect is represented by another anonymous function, which (if required) extracts the necessary information from the node and defines `expectations`:

```lua
expect(gene:has_child_of_supertype("transcript")).should_be(true)
```

In this example, the expression given to the `expect` function evaluates to `true` if the subgraph reachable from the gene contains a child feature which in the SO is defined as a kind of transcript (i.e. an mRNA, tRNA, rRNA, etc.). The expectation requires this expression to be equal to `true` and will fail if it is not, similar to an assertion in software development lingo.

Aspects can contain multiple expectations. Likewise, multiple aspects can be defined for a type.

### Expectations

The following expectations are currently available:

- `expect(X).should_be(Y)` or `expect(X).should_equal(Y)`
  
  Requires true equality, as in `X == Y`.
  
- `expect(X).should_not_be(Y)`

  Requires true inequality, as in `X ~= Y`.

- `expect(X).should_be_truthy()`

  Requires that `X` evaluates to `true`, e.g. any value which is not `false` or `nil`.

- `expect(X).should_be_falsy()`

  Requires that `X` evaluates to `false`, e.g. `false` or `nil`.

- `expect(X).should_be_smaller_than(Y)` / `expect(X).should_be_larger_than(Y)`

  Requires that `X < Y` or `X > Y` respectively.

- `expect(X).should_have_key(Y)` / `expect(X).should_not_have_key(Y)`

  Requires that `X` is a table and contains a (or no) value for key `Y`.

- `expect(X).should_error()` 

  Requires that `X` is a function call which causes a runtime error.

- `expect(X).should_match(Y)` / `expect(X).should_not_match(Y)`

  Requires that the Lua pattern `Y` matches (or does not match) `X`. See the [Lua patterns tutorial](http://lua-users.org/wiki/PatternsTutorial) to learn more about patterns.

- `expect(X).should_contain(Y)` / `expect(X).should_not_contain(Y)`

  Requires that `X` is an array and contains value `Y`.
  
Note that all expectation matchers are written in Lua to make it easier to extend them with new conditions to check for. Their source is stored in the `gtdata/spec` subdirectory of the _GenomeTools_ installation.


### Accessing graph context

To access the annotation graph context of a feature, the API contains methods to traverse the graph and adds convenience functions to answer common queries asking, for example, for the existence of features with certain types as parents or children of the current feature.

Some examples:

```lua
describe.feature("gene", function(gene)
  it("contains all child features within its coordinates", function()
    local gene_rng = gene:get_range()
    for child in gene:children() do
      expect(gene_rng:contains(child:get_range())).should_be(true)
    end
  end)
end)
```

Here the `feature_node:get_children()` iterator is used to traverse all children of the gene node in a depth-first fashion, and to expect the coordinates of each child to be within the gene's range. 

To only enumerate the direct children, for example, one could use a node iterator:
```lua
...
i = gt.feature_node_iterator_new_direct(gene)
cur_child = i:next()
while not(cur_child == nil) do
  local child_rng = cur_child:get_range()
  expect(gene_rng:contains(child_rng)).should_be(true)
  cur_child = i:next()
end
...
```
or just use the `gene:direct_children()` iterator.

We already mentioned the `feature_node:has_child_of_type()` method, which return `true` or `false` depending on whether it was able to find a child with the given type:

```lua
describe.feature("gene", function(gene)
  it("contains a transcript", function()
    expect(gene:has_child_of_type("mRNA")
             or gene:has_child_of_type("tRNA")
             or gene:has_child_of_type("rRNA")
             or gene:has_child_of_type("ncRNA")).should_be(true)
  end)
end)
```
Note that currently the types are matched exactly. If support for more general queries is added in the future, it will be even more straightforward to use a single query like `gene:has_child_of_type("transcript")` satisfied by children of type `mRNA` as well as by children of type `ncRNA`.

Queries are also possible in the other direction, e.g.:

```lua
describe.feature("CDS", function(cds)
  it("is part_of an mRNA", function()
    expect(cds:appears_as_child_of_type("mRNA")).should_be(true)
  end)
end)
```

in which the `feature_node:appears_as_child_of_type()` method returns `true` or `false` according to the chain of parent nodes leading to that CDS feature. 

### Accessing feature contents

To access the information contained in a node, API functions are available, for example, to get information like range, source, score, strand, type, sequence region, etc. See API documentation for more information.
Attributes can be queried using the `feature_node:get_attribute()` method. It returns the attribute value as a string or `nil` if no such attribute is defined in the node. 

Example:
```lua
describe.feature("polypeptide", function(pp)
  it("has a product name associated with it", function()
    expect(pp:get_attribute("product")).should_not_be(nil)
    if (pp:get_attribute("product") ~= nil) then
      local product_length = string.len(pp:get_attribute("product"))
      expect(product_length).should_be_larger_than(0)
    end
  end)
end)
```
This code checks whether a `polypeptide` feature contains a non-empty product name.
It is also possible to obtain information about the input file, e.g. filename and line number.

It is also quite useful to match Lua patterns against attributes, e.g. to validate the correctness of in-house naming schemes:
```lua
describe.feature("gene", function(gene)
  it("adheres to a ID naming scheme, if coding", function()
    local id = gene:get_attribute("ID")
    if gene:has_child_of_type("mRNA") then
      -- e.g. "LmjF.02.0360"
      expect(id).should_match("^"..gene:get_seqid()..".%d%d%d%d")
    else
      -- e.g. "LmjF.03.TRNALYS.01"
      expect(id).should_match("RNA")
    end
  end)
end)
```

In this case, protein-coding genes must adhere to a numbering scheme, while non-coding RNA genes are supposed to follow a different scheme containing the string "RNA" in their ID.

### Accessing genomic context

In some cases, it is not enough to only look at a single connected component (the contents of which are accessible using the graph traversal functions) but to define aspects based on the genomic context of a given feature. That is, one wants to consider overlapping, downstream or upstream features in an aspect.

For example, let us consider a genome annotation in which genes are not meant to overlap. Genes are annotated as `gene` features (with `mRNA` and `CDS` subfeatures) and protein products as individual `polypeptide` features which _derive_from_ the `mRNA`. It follows from that fact that for a given interval on a genomic region, at most two CCs should overlap the region: the gene and the polypeptide. Since the gene and the polypeptide (and any other unrelated feature, for that matter) are not connected via _part_of_ edges, one needs to query an external data source for all CCs overlapping a region.

In this software, this external data store is implemented by a _feature index_. A global feature index containing all features in the input annotation can be made accessible to the specification by giving the option `-provideindex` when calling the `gt speck` tool. This feature index is then available using the global variable `feature_index` and can be queried, for example, for every CC overlapping a given range:

```lua
describe.feature("gene", function(gene)
  it("does not overlap an unrelated feature", function()
    overlapping = feature_index:get_features_for_range(gene:get_seqid(),
                                                       gene:get_range())
    -- expect only the gene and the polypeptide in the queried region
    expect(#overlapping).should_be_smaller_than(3)
  end)
end)
```
To be even more exact, one could even traverse the resulting array `overlapping` and query its contents for their types and IDS, making sure that the obtained overlapping features are indeed only the expected ones.

It has to be noted that a feature index requires random access to all features. Hence to build it the `speck` software needs to read and store *all* features from the input GFF in main memory! This must be kept in mind when dealing with very large (e.g. multi-GB) annotations. If no feature index is requested, CCs can be processed independently from each other and are discarded from memory after they have been checked, making this 'streaming' approach much more memory-efficient.

### Accessing sequences

Some important aspects can not be checked using only the annotation but rather require access to the sequence as well.  Sequences are connected to annotations by giving the `-seqfile file.fas` or `-seqfiles file1.fas file2.fas` options to the `gt speck` call, which adds the given files `file.fas` or `file1.fas` and `file2.fas` (GenBank, FASTA, EMBL formats) as sequence sources.

To define which sequence in the sequence file should serve as a source for which sequence region in the annotation, some additional options to `gt speck` are supported:

- `-matchdesc` searches the sequence headers for a description that contains the annotation sequence as a substing. That is, if a feature is on region `chr2` and there is a sequence with header `chr2` or `newchr2`, `chr2 foo bar`, `chr22`, or the like, the feature will be located on that sequence.
- `-matchdescstart` works similarly to `-matchdesc`, but anchors the search to the start of the sequence headers up to the first whitespace. That is, if a feature is on region `chr2`, it would be located on a sequence with header `chr2` or `chr2 foo bar` but not `newchr2` or `chr22`. This option is useful if the set of sequence regions is not prefix-free (as, for example, with the aforementioned `chr2` and `chr22`).
- `-usedesc` checks if the sequence ID begins with a string, followed by a colon
and a range of positions (as e.g. in `III:1000001..2000000`) and if
this is the case, interpret the first part as a sequence header
(i.e. `III`) and the rest as an offset.
- `-regionmapping` takes a mapping file in Lua syntax defining
a mapping of sequence IDs to names of sequence files in form of a hash
or a function, referring to the first sequence of each file.

Of these options, `-matchdesc` and `-matchdescstart` are the most commonly used ones. If there are ambiguous matches, i.e. if a sequence region can match more than one sequence, an error will be reported.

An example call would be then, for example:
```
$ gt speck -specfile testdata/testspec.lua \
           -seqfile LmjF_v6.1_all_20131105.fa \
           -matchdescstart \
           Lmajor.gff3.gz
```
to connect the annotation `Lmajor.gff3.gz`  to the sequence `LmjF_v6.1_all_20131105.fa` using sequence header matching up to the first whitespace.

Once the sequence-region-to-sequence mapping has been established, it is easy to obtain the sequence for a given feature node. The mapping is available in the specification file in a global variable `region_mapping`, which can be used in the `feature_node:extract_sequence()` method:
```lua
describe.feature("gene", function(gene)
  it("does not span a contig separator sequence (100 Ns)", function()
    local seq = string.lower(gene:extract_sequence("gene", false,
                                                   region_mapping))
    expect(seq).should_not_match(string.rep("n", 100))
  end)
end)
```
This would extract the DNA sequence for the gene according to the mapping in `region_mapping` and check whether it contains stretches of 100 Ns or more.

For some feature types, it makes sense to extract the sequences of multiple child nodes, e.g. in the case of transcripts. This is done by giving `true` as a second parameter to `feature_node:extract_sequence()` and specifying the type of the child nodes:   
```lua
describe.feature("mRNA", function(mrna)
  it("has CDS with no internal stop codons", function()
    local seq = mrna:extract_sequence("CDS", true, region_mapping)
    local translation = gt.translate_dna(string.sub(seq, 1, -3))
    expect(translation).should_not_match("\*")
  end)

  it("has CDS ending on a stop codon", function()
    local seq = mrna:extract_sequence("CDS", true, region_mapping)
    local translation = gt.translate_dna(string.sub(seq, -3, -1))
    expect(translation).should_match("\*")
  end)
end)
```
In this case, for every `mRNA` feature the sequences of the `CDS` child features beneath it are joined and translated to obtain a protein sequence, which is then searched for stop codons.

If there are no nodes satisfying the type request, e.g. if there are no CDS given as children of this mRNA, a zero length string is returned.

Note that since both aspects in the example above require the protein sequence, it might make sense to extract it only once and make it available to both by placing it outside of the aspects:
```lua
describe.feature("mRNA", function(mrna)
  local seq = mrna:extract_sequence("CDS", true, region_mapping)
  
  it("has CDS with no internal stop codons", function()
    local translation = gt.translate_dna(string.sub(seq, 1, -3))
    expect(translation).should_not_match("\*")
  end)

  it("has CDS ending on a stop codon", function()
    local translation = gt.translate_dna(string.sub(seq, -3, -1))
    expect(translation).should_match("\*")
  end)
end)
```
Doing so eliminates one redundant sequence extraction and can improve the run time of checking this specification.

### Dynamic aspects

The specification is technically a program written in a programming language, containing functions (aspects) which are iteratively invoked to check every feature covered by the specification. This allows us, for example, to relate features to each other and define expectations based on the history of already seen features.

For example, consider the `Derives_from` attribute given in a polypeptide feature. If we know there is no protein splicing or other forms of posttranslational modification modeled in our annotation, we can expect every mRNA to only give rise to one polypeptide. That means we need to check for duplicate `Derives_from` values in our polypeptide features -- any duplicate must be a result of a curation or conversion error!

This can be implemented by defining a global state, for example a Lua table, which is updated while the individual polypeptides are checked and makes sure that no ID is seen twice:
```lua
-- global table, initialized with nil
derives_from = {}

-- successively fills/checks for duplicates
describe.feature("polypeptide", function(pp)
  it("has a unique Derives_from attribute", function()
    local dfrom = pp:get_attribute("Derives_from")
    expect(dfrom).should_not_be(nil)
    if dfrom ~= nil then
      expect(derives_from).should_not_have_key(dfrom)
      derives_from[dfrom] = true
    end
  end)
end)
```
Here we first expect that every polypeptide has a `Derives_from` attribute. We then get its value and check whether it exists in the table of already seen IDs. The check is satisfied if there is no such entry, and at the end the current ID is added to the table of seen IDs.

This is only a very simple example. As we have the full power of a programming language at our fingertips, it is easy to craft arbitrarily complex checks based on global state or additional information. For example, if the value of an attribute must correspond to a value in a text file, it is possible to use Lua file access functions to read this file into a global table and then have expectations in various aspects access that information.
To structure such additional code, it is possible to use the Lua `require` statement to pull in code snippets defined elsewhere, and to avoid code duplication and enable reuse if such code is to be used in several specifications. 

### Meta, sequence and region node access

In addition to feature nodes, it is also possible to define aspects on region nodes (representing `##sequence-region` lines in GFF files):

```lua
describe.region(function(region)
  it("has sequence IDs starting with organism shorthand", function()
    expect(region:get_seqid()).should_match("^LmjF.%d%d$")
  end)

  it("starts at coordinate 1", function()
    expect(region:get_range():get_start()).should_be(1)
  end)
end)
```
as well as meta nodes (other `##` lines in GFF):

```lua
describe.meta(function(meta)
  it("uses valid feature-ontology URLs", function()
    if meta:get_directive() == "feature-ontology" then
      url = meta:get_data()
      urlpattern = "https?://[%w-_%.%?%.:/%+=&]+"
      expect(string.find(urlpattern)).should_be_truthy()
    end
  end)
end)
```
and finally comments (e.g. any other GFF3 line starting with `#`): 
```lua
describe.comment(function(comment)
  it("is not longer than 80 characters", function()
    expect(string.len(comment:get_comment())).should_be_smaller_than(80)
  end)
end)
```

## Run-time errors

As the specification is evaluated as a Lua program depending on external input, it is possible for API calls and expectations to fail with errors at run-time, that is, while the check is performed. This can happen, for example, if a feature is queried for a nonexistant attribute (returning `nil`) and the result is blindly used without checking it. That is, an aspect check can not only result in definite success or failure, but it can also fail for other reasons. 

During the development of a specification it might be desirable to stop the checking as soon as a run-time error occurs. That allows the spec author, for example, to fix programming errors like unchecked accesses and re-run the check with a more robust specification. In other contexts, one might want the check to continue and collect all the errors to be reported later (e.g. to get a general idea of how many errors there are, or how long the whole check takes. This behaviour is influenced by the `gt speck` option `-failhard`. If this option is set to `no` (default) then execution does not stop when a runtime error is executed, but the error message and context are recorded for later reporting. If it is set to `yes` then the execution stops at the first runtime error, printing the error message and location in the code.

## Understanding result output

The `gt speck` tool supports two modes of output: 

- a *short overview mode*, which only displays bare success/failure/error statistics for each aspect, and 
- a *detailed output mode* (activated by the `-v` option given to the `gt speck` call) which also displays full information about every unmet expectation, and the exact offending values which caused that expectation to fail.

The following two subsections explain how to read this output.

### Overview output

In the overview, all checked aspects for every type encountered in the annotation are listed, along with result statistics describing successes, failures and runtime errors for each aspect.

Example output:
```
$ gt speck -specfile testdata/testspec.lua -seqfile LmjF_v6.1_all_20131105.fa -matchdescstart Lmajor.gff3.gz
According to the specification in testdata/testspec.lua,

a gene feature
  - contains all child features within its coordinates (9284 successes)
  - does not overlap an unrelated feature (9284 runtime errors)
  - adheres to a ID naming scheme, if coding (9284 successes)
  - contains a transcript (9284 successes)
  - is not suspiciously short (>30nt) (9284 successes)
  - does not span a contig separator sequence (100 Ns) (9284 successes)
...
```
reporting that there were six defined aspects for the `gene` feature type, and with the exception of the second one, all were successful for the 9284 genes in the annotation. (In this case, the runtime errors were caused by a missing `-provideindex` switch as the aspect in question requires a feature index.)

The default output reports these statistics in terms of numbers of features. It is also possible to output the raw number of expectations independently from the number of features (obviously only interesting if there are aspects with more than one expectation). Success statistics are given as the number of expectations if the option `-allexpects` is given.

Finally, the total number of CC and types in the annotation is printed, as well as the total number of checks performed. The total check run time is given as the final output: 

```lua
Traversed 17888 CCs (3 feature types), checked 132976 nodes for 16 aspects.
Finished in 5.044981 s.
```

### Detailed output

In addition to the overview, the detailed output also contains -- beneath every aspect summary line -- a list of all nodes which caused at least one expectation to fail, together with information to identify the offending node in the input:

- the value of the `ID` attribute of the node (if it has one),
- the input file name, and
- the input line number.

To make it clear which expectation has failed, the line number of the expectation in the specification file is also printed, together with the values which failed. For example, in the case of transcripts with internal stop codons compared by `expect().should_not_match("\*")`, the protein sequences and the pattern are output:
```
$ gt speck -v -provideindex -specfile ... -seqfile ... Lmajor.gff3.gz
...
a mRNA feature
  - has CDS with no internal stop codons (8305 successes, 2 failures)
      offending node #1 (LmjF.12.0867:mRNA, from Lmajor.gff3.gz, line 9259):
         testdata/testspec.lua:56: MLRCAPSKLFRAWAAEEDDASAPRTTFRNVRPGRLLRL
         WMQEGYLHQQRLEQVCFAPLSAYGVVPGSYCDPLLYNTRWHVANVGHWYMDADELFRIEDWQPR
         EPDDPLEMFPRPPPMLLRWDE...ADAAAARAAEAAHNLAMARHRRLFGDTSGAPSGPKAPLPT
         CAPGPPLPSGRSRSSGARAVGSGPVCGAGARDG*SEHG matches pattern *
      offending node #2 (LmjF.35.1120:mRNA, from Lmajor.gff3.gz, line 46995):
         testdata/testspec.lua:56: MSVSLFARA...EVLYCTG*GYKYFEDMKQQLQHTLPN
         AQEVRIVGGTYPTPPARALAAKVCSTAFLASLGVALAGQQLVFLPPTVQRGMLIGAGFLLNMIG
         KTLLDKYGDSSEASS matches pattern *
...
```

To make it easier to use speck as a web service in or another automated context, we also provide HTML, JSON and tabular (tab-separated) text output formats (using the `-output` option). Moreover, custom output drivers can be written with relatively little effort using a Lua-based templating system. As an example, one could start from the default coloured text output driver (https://github.com/genometools/genometools/blob/master/gtdata/spec/output_drivers/text) and adjust the output from there.

## Example

This section shows a complete specification file as an example for how it could look like for a whole genome (in this case, _Leishmania major_).

```lua
derives_from = {}

describe.feature("gene", function(gene)
  it("contains a transcript", function()
    expect(gene:has_child_of_type("mRNA")
             or gene:has_child_of_type("tRNA")
             or gene:has_child_of_type("snRNA")
             or gene:has_child_of_type("snoRNA")
             or gene:has_child_of_type("rRNA")
             or gene:has_child_of_type("SLRNA")
             or gene:has_child_of_type("ncRNA")).should_be(true)
  end)
  
  it("appears as a top-level feature", function()
    expect(gene:get_attribute("Parent")).should_be(nil)
  end)

  it("contains all child features within its coordinates", function()
    for child in gene:get_children() do
      local gene_rng = gene:get_range()
      local child_rng = child:get_range()
      expect(child_rng:get_start() >= gene_rng:get_start()
               and child_rng:get_end() <= gene_rng:get_end()).should_be(true)
    end
  end)

  it("does not overlap an unrelated feature", function()
    fs = feature_index:get_features_for_range(gene:get_seqid(), gene:get_range())
    -- expect only the gene and the polypeptide in this region
    expect(#fs).should_be_smaller_than(3)
  end)

  it("adheres to a ID naming scheme, if coding", function()
    if gene:has_child_of_type("mRNA") then
      expect(gene:get_attribute("ID")).should_match("^"..gene:get_seqid()
                                                       ..".%d%d%d%d")
    else
      expect(gene:get_attribute("ID")).should_match("RNA")
    end
  end)

  it("is not suspiciously short (>30nt)", function()
    local rng = gene:get_range()
    expect(rng:get_end() - rng:get_start() + 1).should_be_larger_than(30)
  end)

  it("does not span a contig separator sequence (100 Ns)", function()
    local seq = string.lower(gene:extract_sequence("gene", false, region_mapping))
    expect(seq).should_not_match(string.rep("n", 100))
  end)
end)

describe.feature("mRNA", function(mrna)
  it("has a coding sequence", function()
    expect(mrna:has_child_of_type("CDS")).should_be(true)
  end)

  it("has CDS with no internal stop codons", function()
    local seq = mrna:extract_sequence("CDS", true, region_mapping)
    expect(gt.translate_dna(string.sub(seq, 1, -3))).should_not_match("\*")
  end)

  it("has CDS ending on a stop codon", function()
    local seq = mrna:extract_sequence("CDS", true, region_mapping)
    expect(gt.translate_dna(string.sub(seq, -3, -1))).should_match("\*")
  end)
end)

describe.feature("polypeptide", function(pp)
  it("is unique in its Derives_from", function()
    local dfrom = pp:get_attribute("Derives_from")
    expect(dfrom).should_not_be(nil)
    expect(derives_from).should_not_have_key(dfrom)
    derives_from[dfrom] = true
  end)

  it("has a product name associated with it", function()
    expect(pp:get_attribute("product")).should_not_be(nil)
    if (pp:get_attribute("product") ~= nil) then
      expect(string.len(pp:get_attribute("product"))).should_be_larger_than(0)
    end
  end)
end)

describe.meta(function(meta)
  it("only uses valid URLs in the feature-ontology directive", function()
    if meta:get_directive() == "feature-ontology" then
      url = meta:get_data()
      expect(string.find(url, "https?://[%w-_%.%?%.:/%+=&]+") or
             string.find(url, "ftp://[%w-_%.%?%.:/%+=&]+")).should_be_truthy()
    end
  end)
end)

describe.region(function(region)
  it("has sequence IDs starting with organism shorthand", function()
    expect(region:get_seqid()).should_match("^LmjF.%d%d$")
  end)

  it("starts at coordinate 1", function()
    expect(region:get_range():get_start()).should_be(1)
  end)
end)

describe.comment(function(comment)
  it("is not longer than 80 characters", function()
    expect(string.len(comment:get_comment())).should_be_smaller_than(80)
  end)
end)

describe.sequence(function(seq)
  it("has descriptions starting with organism shorthand", function()
    expect(seq:get_description()).should_match("^LmjF.")
  end)

  it("is not empty", function()
    expect(seq:get_sequence_length()).should_be_larger_than(0)
  end)
end)

```

## DSL API documentation

The DSL is based on [Lua](http://www.lua.org), so to get a feeling for the general syntax and overall behaviour of the language it is a good idea to check out the Lua ["Getting started" resources](http://www.lua.org/start.html). A more comprehensive API documentation of the complete _GenomeTools_ Lua bindings can be found at http://genometools.org/docs.html.

 By default, all functions of the _GenomeTools_ Lua API are contained in the `gt` table. That is, all functions calls must be prefixed with `gt`. For example, one writes `gt.show()` to call the `show()` function. `gt.export()` or `gt.re()` will export the `gt` table to the global environment, which makes the prefix unnecessary (but clutters your global environment).
If a function is documented as "returns an array", this means that the function returns a table where only consecutive integer keys from 1 on are used and which can be traversed with the Lua `ipairs()` function. 

### Node access

This section describes how to query nodes in the annotation graph for their content and traverse the graph.

#### Generic node API

These methods are available for all node types. 

 - `genome_node:get_filename()`

 Returns the filename of `genome_node`.

 - `genome_node:get_range()`
 
 Returns the range of `genome_node`.
 
 - `genome_node:get_seqid()`
 
 Returns the sequence id of `genome_node`.
 
 - `genome_node:mark()`

 Mark `genome_node`.

 - `genome_node:is_marked()`

 Returns `true` if `genome_node` is marked, `false` otherwise.

 - `genome_node:contains_marked()`

 Returns `true` if `genome_node` contains a marked node, `false` otherwise. 

#### Feature nodes

 - `feature_node:get_strand()`

 Returns the strand of `feature_node` (`+`/`-`/`.`/`?`).

 - `feature_node:get_source()`

 Returns the source of feature_node.
 
 - `feature_node:get_score()`

 Returns the score of `feature_node`.

 - `feature_node:get_attribute(attrib)`

 Returns the `attrib` attribute of `feature_node` as a string.

 - `feature_node:children(attrib)`

 Returns a Lua iterator enumerating all children of `feature_node` in a depth-first manner.

 - `feature_node:children_of_type(type)`

 Returns a Lua iterator enumerating all children of `feature_node` in a depth-first manner, if they are of type `type`.

 - `feature_node:children_of_supertype(type)`

 Returns a Lua iterator enumerating all children of `feature_node` in a depth-first manner, if they are a of a subtype of `type`.

 - `feature_node:children_matching_type(type_pat)`

 Returns a Lua iterator enumerating all children of `feature_node` in a depth-first manner, if their type matches the pattern `type_pat` .

 - `feature_node:get_exons()`

 Returns an array containing the exons of `feature_node`. 

 - `feature_node:get_type()`

 Return type of `feature_node` as string.

 - `feature_node:has_child_of_type()`

 Returns `true` if a child node of `feature_node` exists with type `type`, `false` otherwise. This node needs not be a direct child, it can be a child of a child and so on.
 
 - `feature_node:appears_as_child_of_type()`

 Returns `true` if one of the parent nodes of `feature_node` in the current path from the root node is of type `type`, `false` otherwise. (If `feature_node` has multiple parents, the aspect check will be called multiple times, once for each path leading to this node.)

 - `feature_node:extract_sequence(type, join, region_mapping)`
 
  Extract the sequence of `feature_node`. If `join` is `false` and `feature_node` has type `type` the sequence is returned (using `region_mapping` to get it). If `join` is `true` and `feature_node` has children of type `type` their joined sequences are returned. If none of the above applies `nil` is returned.

 - `feature_node_iterator_new(feature_node)`

 Returns a new feature node iterator which performs a depth-first traversal of `feature_node` (including `feature_node` itself).

 - `feature_node_iterator_new_direct(genome_node)`

 Returns a new feature node iterator which iterates over all direct children of `feature_node` (without `feature_node` itself).

 - `feature_node_iterator:next()`

 Returns the next node for `feature_node_iterator` or `nil` if there is none. 


#### Meta nodes

 - `meta_node:get_directive()`

 Return directive of `meta_node` as string.

- `meta_node:get_data()`

 Return data of `meta_node` as string. 

#### Region nodes

For region nodes, use the generic `genome_node:get_range()` and `genome_node:get_seqid()` methods to access their content.

#### Sequence nodes

 - `sequence_node:get_description()`

 Return description (header) of `sequence_node` as string.

- `sequence_node:get_sequence()`

 Return sequence of `sequence_node` as string. 
 
- `sequence_node:get_sequence_length()`

 Return sequence length of `sequence_node`. 
 
 
### Ranges

 - `range:get_start()`
 
 Returns start of `range`.
   
 - `range:get_end()`

  Returns end of `range`.

 - `range:overlap(other_range)`

  Returns `true` if `range` and `other_range` overlap, `false` otherwise.

 - `range:overlap_delta(other_range, delta)`
 
  Returns `true` if `range` and `other_range` overlap with delta `delta`,
   `false` otherwise.

 - `range:length()`
 
  Returns the length of `range`.

 - `range:contains(other_range)`

  Returns `true` if `range` contains `other_range`, `false` otherwise.

 - `range:join(other_range)`

  Returns a new range consisting of `range` and `other_range` joined.

 - `range:within(point)`

  Returns `true` if `point` lies within `range`, `false` otherwise.

### Feature index 

- `feature_index_memory_new()`

 Returns a new FeatureIndex object storing the index in memory.

- `feature_index:add_gff3file(gff3file)`

 Add all features from all sequence regions contained in `gff3file` to `feature_index`.

- `feature_index:add_region_node(region_node)`

 Add `region_node` to `feature_index`.

- `feature_index:add_feature_node(feature_node)`

 Add `feature_node` to `feature_index`, implicitly creating sequence region if not present before.

- `feature_index:get_features_for_seqid(seqid)`

 Returns the feature nodes for sequence ID `seqid` in an array.

- `feature_index:get_features_for_range(seqid, range)`

 Returns the genome features for sequence ID `seqid` within `range` in an array.

- `feature_index:get_first_seqid()`

 Returns the first sequence ID stored in `feature_index`.

- `feature_index:get_seqids()`

 Returns an array containing all sequence IDs stored in `feature_index`.
 
- `feature_index:get_range_for_seqid(seqid)`

 Returns the range covered by features of sequence ID `seqid` in `feature_index`.

- `feature_index:get_coverage(seqid, maxdist)`

 Computes the coverage for the sequence ID `seqid`. The optional `maxdist` parameter denotes the maximal distance two features can be apart without creating a new Range. Returns an array of Ranges denoting parts the of seqid covered by features.

- `feature_index:get_marked_regions(seqid, maxdist)`

 Returns an array of Ranges denoting parts of `seqid` which are covered by at least one marked feature. Internally, `get_coverage()` is called and the `maxdist` is passed along.

- `feature_index:get_all_features()`

 Returns an array of all features from `feature_index`. 