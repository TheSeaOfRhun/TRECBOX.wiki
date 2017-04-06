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

returning `q`, a Python `OrderedDict`. The parts of the query, `<title>` and `<desc>` (description), specified by the parameter `TD`, is concatenated to form a block of text. `query_subset_list` is a Python list containing the query IDs to include, in case all the queries in `query_file` is not needed. The last parameter `lucene` is a switch to enable some more processing steps to make the output usable by some search engine, like Lucene. Changing letters to lower case is the only other processing done at this point. `q` then looks like this

```python
{301: "why is a raven like a writing-desk? what the mad hatter said"}
```

The Python dict can then be written out as a well-formed XML file using

```python
def write_xml(self, o_dir, oqf):
        
        # Build the query XML, and write it out to disk.

        soup = BeautifulSoup("<trick></trick>", "xml")

        # float n query tags in the soup

        for num in self.q:
            T_top = soup.new_tag("TOP")
            T_num = soup.new_tag("NUM")
            T_num.string = str(num)
            T_text = soup.new_tag("TEXT")
            T_text.string = self.q[num]
            T_top.append(T_num)
            T_top.append(T_text)
            soup.trick.append(T_top)
            
        # Drop the XML declaration, remove <trick>, write it out.

        o_file = os.path.join(o_dir, oqf)
        with open(o_file, "w") as f:
            f.write("\n".join(soup.prettify().split("\n")[2:-1]))

        self.oqf = o_file
        return self.oqf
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
def __hack_n_hew(self):

        # sanitize old TREC topics for a system's consumption: add
        # closing tags and return a bowl of soup

        with open(self.iqf, "r") as f_:
            txt = f_.read()
            
        in_tag = False
        s = ""
        c_ = ""

        stack = []
        stack1 = []
        
        for c in txt:
            if c == "\n" or c == "\r" or c == "\t":
                c = " "
            elif c == "<":
                stack1.append(c)
                in_tag = True
            elif c == ">":
                if not stack1:
                    continue
                else:
                    stack1.pop()
                s += c
                in_tag = False

                # This block of code makes __hack_n_hew()
                # idempotent. Old TREC SGML topic files (that have no
                # closing tags) will be corrected , and well formed
                # TREC XML topic files will pass through unchanged,
                # ready for consumption by an XML parser.
                #
                # algorithm:
                #
                # Push the first (opening) tag to a stack and then
                # branch depending on what type of tag arrives next
                # from the input stream and what tag is at the top of
                # the stack. Only opening tags are pushed. So at any
                # instant the stack contains opening tags, or is empty
                # if </top> has been read. Here are the situations to
                # handle, depending on the incoming tag:
                #
                # a) opening tag
                # If it is <top> then push. If not then check the
                # top. If the top is also some other opening tag, the
                # incoming tag is sent to the output stream with the
                # closing of the top as a prefix and then pop.
                #
                # b) closing tag
                # i) If the top is its corresponing opening, then pop.
                # ii) If the top holds an opening tag, then the
                # incoming tag is sent to the stream prefixed with the
                # closing of the top, and then pop.
                #
                # NOTE: BAD HACK! The old TREC topic files (1-150)
                # have a <fac></fac> nesting inside <top></top>. I
                # close <fac> immediately with a </fac>, close all
                # tags inside <fac> as usual, and throw away
                # </fac>. This potentially breaks the original
                # structure, leading to a useless <fac></fac> item but
                # solves my problem for the time being because I never
                # make use of the contents of <fac>.

                if s == "<top>":
                    stack.append(s)
                elif s == "</fac>":
                    s = ""
                    continue
                elif self.__is_opening(s):
                    top = stack.pop()
                    if top == "<top>":
                        stack.append(top)
                        stack.append(s)
                    else:
                        stack.append(s)
                        s = self.__closing_of(top) + s
                elif self.__is_closing(s):
                    top = stack.pop()
                    if top != self.__opening_of(s):
                        s = self.__closing_of(top) + s
                        stack.pop()

                c_ += s
                s = ""
                continue

            if(in_tag):
                s += c
            else:
                c_ += c
    
        soup = BeautifulSoup("<trick>" + c_ + "</trick>", "xml")

        for num in soup.find_all("num"):
            num.string = num.string.lstrip().rstrip()
            num.string = re.sub(r'^Number:[ ]*', "", num.string)
        for title in soup.find_all("title"):
            title.string = title.string.lstrip().rstrip()
            title.string = re.sub(r'^Topic:[ ]*', "", title.string)
        for desc in soup.find_all("desc"):
            desc.string = desc.string.lstrip().rstrip()
            desc.string = re.sub(r'^Description:[ ]*', "", desc.string)
        for narr in soup.find_all("narr"):
            narr.string = narr.string.lstrip().rstrip()
            narr.string = re.sub(r'^Narrative:', "", narr.string)

        return soup
```

where

```python
for c in txt:
```

goes through the input text `txt`, a character `c` at a time, building a well-formed XML in a string `c_`. While reading the characters, `__hack_n_hew()` pushes opening tags onto a stack and pops the stack when a closing tag is found. If the stack top holds a opening tag `<x>` at the time when a incoming tag is also an opening tag `<y>`, it creates a closing tag `</x>` to complete the pair for the one at the stack top, pops the stack, encloses the accumulated text within `<x>` and `</x>`, concatenates the block to `c_`, and then pushes `<y>` onto the stack. In this way, the input stream is fixed so that the output stored in `c_` is correct XML. (The comment block on [line 119](https://github.com/TheSeaOfRhun/TRECBOX/blob/master/Query.py#L119), explains the algorithm in detail.)

`parse()` is defined on [line 18](https://github.com/TheSeaOfRhun/TRECBOX/blob/master/Query.py#L18) and `__hack_n_hew()` on [line 90](https://github.com/TheSeaOfRhun/TRECBOX/blob/master/Query.py#L90).

Towards the end, a call to the `BeautifulSoup` constructor, builds a XML within a pair of root tags `<trick>` and `</trick>`,

```python
soup = BeautifulSoup("<trick>" + c_ + "</trick>", "xml")
```

which converts `c_` into a navigable XML representation in memory, and then, after some more trimming of the text, a object `soup` is returned to `parse()`. The rest of `parse()` walks the XML tree using

```python
for top in soup.find_all("top"):
```

going over each query and building a `OrderedDict` `q` out of it. The choice of an `OrderedDict` was made to keep the queries ordered by query IDs found in the `<num>` tag so that it is not necessary to sort the output when writing them to a file. The text can then be modified slightly to meet the input needs of search engines. As for example

```python
def __wipe_punctuations(self, soup):
        for i in soup.find_all(True):
            if i.string:
                # the regex is identical to the value of Python's
                # string.punctuation constant
                i.string = re.sub("[!\"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~]", " ", i.string)
        return soup
```
removes punctuations for Lucene. Then `write_xml(self, o_dir, oqf)` or `write_plaintext(self, o_dir, oqf)` may be used to write out the dict to disk.