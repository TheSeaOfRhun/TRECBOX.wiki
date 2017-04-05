##### CODE

[Query.py](https://github.com/TheSeaOfRhun/TRECBOX/blob/master/Query.py)

The Query class provides an abstraction to read TREC queries into memory. Old [TREC queries](http://trec.nist.gov/data/topics_eng/topics.501-550.txt) have non-standard mark-up. A set of queries in a single text file has no root tag, is enclosed in the `<top>`, `</top>` tag, with query contents having no closing tags, and sometimes a nested `<fac>`, `</fac>` tag pair.

#### STEPS IN NORMALIZING QUERIES

If this is the input to the `parse()` method of the `Query` class:

```xml
<top>
<num> Number: 003 
<title> Why is a raven like a writing-desk?
<desc> Description: 
What the Mad Hatter said.
<narr> Narrative:
An excerpt from the book Alice in Wonderland by Lewis Carroll.
</top>
```

then this snippet of code will normalize it

```python
import sys, os
from Query import Query

q = Query(query_file, "TD", query_subset_list, "lucene")
q.parse()
```

returning `q`, a Python `OrderedDict`. The parts of the query, `Title` and `Description`, specified by the parameter `TD`, is concatenated to form a block of text. `query_subset_list` is a Python list containing the query IDs to include, in case all the queries in `query_file` is not needed. The last parameter `lucene` is a switch to enable some more processing steps to make the output usable by some search engine, like Lucene. Changing letters to lower case is the only ther processing done at this point. `q` then looks like this

```python
{301: "why is a raven like a writing-desk? what the mad hatter said"}
```

The Python dict can then be written out as a well-formed XML file using

```python
q.write_xml(out_dir, out_file)
```

which uses `BeautifulSoup` to build a in-memory XML representation and calls

```python
f.write(soup.prettify())
```

to write it to a file. The dict `key` is placed in a `<NUM>` tag and the `value` in a `<TEXT>` tag. The search engines that consume these queries is configured to read this XML and not worry about picking the query-parts.

```xml
<TOP>
<NUM>301</NUM>
<TEXT>
why is a raven like a writing-desk? what the mad hatter said
</TEXT>
<TOP>
```

#### PARSER DETAILS

The entry point is

```python
q.parse()
```

which calls 

```python
__hack_n_hew()
```

where

```python
for c int txt:
```

goes through the input text `txt`, a character `c` at a time, building a well-formed XML in a string `c_`. While reading the characters, `__hack_n_hew()` pushes opening tags onto a stack and pops the stack when a closing tag is found. If the stack top holds a opening tag `<x>` at the time when a incoming tag is also an opening tag `<y>`, it creates a closing tag `</x>` to complete the pair for the one at the stack top, pops the stack, encloses the accumulated text within `<x>` and `</x>`, concatenates the block to `c_`, and then pushes `<y>` onto the stack. In this way, the input stream is fixed so that the output stored in `c_` is correct XML.

`parse()` is defined on [line 18](https://github.com/TheSeaOfRhun/TRECBOX/blob/master/Query.py#L18) and `__hack_n_hew()` on [line 90](https://github.com/TheSeaOfRhun/TRECBOX/blob/master/Query.py#L90). On [line 119](https://github.com/TheSeaOfRhun/TRECBOX/blob/master/Query.py#L119), the algorithm is described in more detail in a block of comment.

Finally, a call to the `BeautifulSoup` constructor, builds a XML within a pair of root tags `<trick>` and `</trick>`,

```python
soup = BeautifulSoup("<trick>" + c_ + "</trick>", "xml")
```

which converts `c_` into a navigable XML representation in memory, and then, after some more trimming of the text, a object `soup` is returned to `parse()`. The rest of `parse()` walks the XML tree using

```python
for top in soup.find_all("top"):
```

going over each query and building a `OrderedDict` `q` out of it. The choice of an `OrderedDict` was made to keep the queries ordered by query IDs found in the `<num>` tag. The text can then be modified slightly to meet the input needs of search engines. As for example

```python
__wipe_punctuations(soup)
```
removes punctuations for Lucene. Then `write_xml(self, o_dir, oqf)` or `write_plaintext(self, o_dir, oqf)` may be used to write out the dict to disk.