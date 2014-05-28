**ATTENTION: Work in progress.**

The _GenomeTools_ annotation format parsers go to great lengths to make sure that the input (e.g. from GFF3 or GTF files) is valid and meaningful. On the parser level, this is done by strict enforcing of e.g. the [GFF3 specification](http://www.sequenceontology.org/gff3.shtml) or alternatively by automatic correction of potentially problematic content (`-tidy` option).

However, the parsers only address problems with the potential to result in an incomplete or ambiguous [annotation graph](http://genomebiology.com/2005/6/5/R44), e.g. by inserting pseudo nodes, adding missing region nodes, or ensuring uniqueness of ID tags whenever necessary and possible. Note that to a certain degree this also includes semantic checking, e.g. evaluation of the length of `Gap` attributes in comparison to the length of the aligned feature. Another example would be to ensure that parent-child connections are valid according to the [Sequence Ontology](http://www.sequenceontology.org) (SO), i.e. making sure that they reflect existing SO _part_of_ relationships. Still, such checks only cover the minimum of what would be expected of a biologically meaningful annotation -- which is perfectly fine for an annotation representation meant to be generic and hence free from arbitrary restrictions.
For instance, in the GFF3 specification there is only a basic set of reserved attributes for very general metadata such as `Name`, `Ontology_term`, `Dbxref`, `Derives_from` etc.  It does not give rules for how real-life data should be represented in the format. The functional annotation of a protein product, for example, could be stored in the associated `mRNA` or `CDS` features, or there could be a `polypeptide` feature which _derives_from_ an `mRNA` or `CDS`, storing this information. And continuing with this example, there is no rule how evidence information is supposed to be stored in the attribute fields (simple key-value pairs).

This reality has led to a variety of _de facto_ subformats, which conform to the general GFF3 format but have different ways of approaching these more specific semantic representation issues. Many annotators, annotation pipelines or genome projects have established 'in-house standards' with their own set of rules. Often these result from the variety of different software used for both automatic and manual annotation, merged at the end for data exchange or publication e.g. in GFF files. Sometimes GFF is only created for these purposes, with the original data stored in a database, e.g. in [Chado](http://gmod.org/wiki/Chado) format. That adds a potential for mismatches between the annotation (and sequence) stored in the database and the exported files. 

This leads to a need of the following:

* A clear specification of how genomic entities are represented in the annotation graph, i.e.
  * what types are to be used
  * how they should be connected to form the graph
  * which information goes into which attribute, and
  * how the values of these attributes are structured internally,
* a set of arbitrary rules (similar to assertions) describing conditions held to be true in each feature of a given type,
* a way to relate annotations to their sequences and define constraints combining both annotation and sequence,
* a language to define these in, and finally
* a software tool to verify that annotations conform to these guidelines.

One could think of writing a simple Perl/Ruby/Python/... script to process the text file and do the checking, but the overhead of parsing, verifying and connecting the individual lines of the file would dominate the script, let alone the implementation of graph operations to check constraints on connectivity. In this approach the details of the specification will be interweaved with the program logic for parsing and traversing the annotation data, making it difficult and error-prone to develop, maintain and reuse such scripts. Instead, it is very convenient to use a domain-specific language (DSL) to define the rules to be checked (and how to check them). A similar problem has been faced by the software development community, where a mechanism for definition and verification of the behaviour of components at run time is also required, e.g. to do unit testing. For several years now, [behaviour-driven development](http://dannorth.net/introducing-bdd) tools like [Rspec](http://rspec.info) and/or [Cucumber](http://cukes.info) have provided DSLs for defining runtime tests, e.g. (from the RSpec documentation):

```ruby
describe Order do
  it "sums the prices of its line items" do
    order = Order.new
    order.add_entry(LineItem.new(:item => Item.new(
      :price => Money.new(1.11, :USD)
    )))
    order.add_entry(LineItem.new(:item => Item.new(
      :price => Money.new(2.22, :USD),
      :quantity => 2
    )))
    expect(order.total).to eq(Money.new(5.55, :USD))
  end
end
```

In this example, the entity `Order` is defined by an _aspect_ of its behaviour. In this case, an example `Order` object is created and the result of invoking some of its methods is obtained and compared to an _expectation_ (similar to an assertion in the traditional sense). Invoking this checking code using the Rspec engine will then produce a report listing the checked aspects, and whether all expectations were met. If this was not the case, the offending values are output. 

In the context of annotation checking, one could now think of replacing classes by feature types, and to check reality against expectations on every instance of a feature type instead of creating example objects. This way, one could construct definitions like:

```lua
describe.feature("gene", function(gene)
  it("is not suspiciously short (>30nt)", function()
    local rng = gene:get_range()
    expect(rng:get_end() - rng:get_start() + 1).should_be_larger_than(30)
  end)
end)
```

in a separate specification file, and have it run against a potentially large set of annotations, gathering statistics in the process.

## A _GenomeTools_-based checking tool

Enter the `gt speck` tool for **semantic, automated, Rspec-Like annotation checking**. 
It takes a definition formatted as above, written in a DSL based on [Lua](http://www.lua.org), and outputs a report very similar to the one created by Rspec:

![Example call](https://dl.dropboxusercontent.com/u/18691017/speccall.png)

(example run with example [specfile below](https://github.com/genometools/genometools/blob/master/testdata/testspec.lua) and the _Leishmania major_ sequence and annotation as input)

Adding the `-v` option to the `gt speck` call will add extra output for each offending feature, including its source file and line number, as well as the details (location, error message) of the unmet expectations.

In the specfiles, all methods defined in the [Lua API documentation](http://genometools.org/docs.html) can be used, as well as some [[additional convenience methods]] only available in this context. The code driving the checker and the DSL is written in C and reasonably fast. Notable exceptions are the expectation matchers (`should_be`, `should_match`, `should_be_larger_than`, ...) which are written in Lua to make it easier to extend them with new conditions to check for. Their [source](https://github.com/genometools/genometools/blob/master/gtdata/spec/speclib.lua) is stored in the `gtdata` directory.

## Some definition examples:

Simple graph-based parent-child checking:
```lua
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
end)

describe.feature("mRNA", function(mrna)
  it("has a coding sequence", function()
    expect(mrna:has_child_of_type("CDS")).should_be(true)
  end)
end)
```

Iterators over child features:
```lua
describe.feature("gene", function(gene)
  it("contains all child features within its coordinates", function()
    for child in gene:get_children() do
      local gene_rng = gene:get_range()
      local child_rng = child:get_range()
      expect(child_rng:get_start() >= gene_rng:get_start()
               and child_rng:get_end() <= gene_rng:get_end()).should_be(true)
    end
  end)
end)
```

Attribute access and matching:
```lua
describe.feature("gene", function(gene)
  it("adheres to a ID naming scheme, if coding", function()
    if gene:has_child_of_type("mRNA") then
      expect(gene:get_attribute("ID")).should_match("^"..gene:get_seqid()
                                                       ..".%d%d%d%d")
    else
      expect(gene:get_attribute("ID")).should_match("RNA")
    end
  end)
end)

describe.feature("polypeptide", function(pp)
  it("has a product name associated with it", function()
    expect(pp:get_attribute("product")).should_not_be(nil)
    if (pp:get_attribute("product") ~= nil) then
      expect(string.len(pp:get_attribute("product"))).should_be_larger_than(0)
    end
  end)
end)
```

Sequence access, matching, connecting sequences and annotations:
```lua
rm = gt.region_mapping_new_seqfile("LmjF_v6.1_all_20131105.fa")

describe.feature("gene", function(gene)
  it("does not span a contig separator sequence (100 Ns)", function()
    local seq = string.lower(gene:extract_sequence("gene", false, rm))
    expect(seq).should_not_match(string.rep("n", 100))
  end)
end)

describe.feature("CDS", function(cds)
  if not (cds:appears_as_child_of_type("ncRNA")
            or cds:appears_as_child_of_type("snRNA")
            or cds:appears_as_child_of_type("snoRNA")
            or cds:appears_as_child_of_type("tRNA")
            or cds:appears_as_child_of_type("rRNA")) then
    it("does not contain internal stop codons", function()
      local seq = cds:extract_sequence("CDS", false, rm)
      expect(gt.translate_dna(string.sub(seq, 1, -3))).should_not_match("\*")
    end)

    it("ends on a stop codon", function()
      local seq = cds:extract_sequence("CDS", false, rm)
      expect(gt.translate_dna(string.sub(seq, -3, -1))).should_match("\*")
    end)
  end
end)
```

Leveraging scripting language power:
```lua
derives_from = {}
describe.feature("polypeptide", function(pp)
  it("is unique in its Derives_from", function()
    local dfrom = pp:get_attribute("Derives_from")
    expect(dfrom).should_not_be(nil)
    expect(derives_from).should_not_have_key(dfrom)
    derives_from[dfrom] = true
  end)
end)
```

Checking is also supported for non-features (comments, regions, inline sequences):
```lua
describe.meta(function(meta)
  it("only uses valid URLs in the feature-ontology directive", function()
    if meta:get_directive() == "feature-ontology" then
      expect(meta:get_data()).should_match("https?://[%w-_%.%?%.:/%+=&]+")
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

