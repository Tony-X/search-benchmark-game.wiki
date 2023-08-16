# Overview 

Inverted index contains term dictionary and postings. Each term maps to a posting list. The posting list encodes IDs of the documents which contain the associated term. Searching starts with term dictionary lookup to obtain posting list, followed by decoding the posting list to extract document occurrence information. 

Posting minimally needs to contains matching docids and the per-doc frequency (for scoring). Additionally, there could be per-occurrence information in the posting.

Ranking functions often require access to the length of each document, also named norms, so the inverted index needs to store them on per-document basis. 

**Lucene**
* termdict
* postings
    * docids
    * freqs
    * per-occurrence payload
    * positions (can be viewed as one specialized payload)
    * offset (another specialized payload)

**Tantivy**
* termdict
* postings
    * docids
    * freqs
    * positions


This document focuses on the common things among the two engines and discuss the similarity and difference of their implementations. 

For simplicity, the document assumes there is only one field in the index. 

# Postings Encoding

**tantivy posting files**
* docs and freq (.idx)
* positions (.pos)
* field norms (.fieldnorm)

**Lucene posting files**
* docs and freq (.doc)
* positions (.pos)
* offset and payloads (.pay)
* field norms (.nvd .nvm)

**We will focus on docids and frequencies.**

Tantivy was inspired by Lucene. In both of the engines, for a given term, its postings are encoded in consecutive blocks. Each blocks holds up to 128 docids. A full block that contains 128 docids is encoded in a more compact format than a partial block. As a visual aid, a term that has 517 docs in its posting lists is encoded as the following. 

```
┌────────────────┬────────────────┬────────────────┬────────────────┬─────────────────────────┐
│                │                │                │                │                         │
│   Full Block   │   Full Block   │   Full Block   │   Full Block   │  Partial Block (5 docs) │
│                │                │                │                │                         │
└────────────────┴────────────────┴────────────────┴────────────────┴─────────────────────────┘
```

The block internally have two sections, one for docids and another for frequencies.

```
  Full or Partial Block 
 ┌────────────────┬────────────────┐
 │    doc ids     │    doc freqs   │
 └────────────────┴────────────────┘
```

With that as the representation of the postings of one term. The full file contains the postings just like above term after term. 

## Posting block encoding details

### Encoding full block (128 docs)
General idea: when building the postings we know the full list of the docids and their frequencies. Moreover, we can sort by the docids so they can be delta-encoded. Delta-encoding refers to storing the delta to the previous value instead of the value as-is. 

For frequencies and the delta-encoded docids, bit-packing is applied. Specifically, bit-packing looks at the max value from the 128 values and determines the bit-width of the max value. E.g. if the largest value within the block is 43 (0b101011, 6-bit), each value will be encoded with 6 bit.

That's the basic story for both engines. Lucene specifically tries to better compress the values during the bit-packing process with additional support for exceptionally large values (up to 8 per block). The hope is to achieve overall less bits used by choosing smaller bit-width for the rest of the values while spending one extra byte per exception value.

### Encoding full block example
The following goes through a basic example of how block encoding would work with a list of documents and frequencies. Say we have the following documents and frequencies:
```
Docs: [3, 5, 28, 19]
Freqs: [2, 7, 3, 4]
```
The first step would be to sort the documents and frequencies, so now we have:
```
Docs: [3, 5, 19, 28]
Freqs: [2, 7, 4, 3]
```
Now we can delta encode the documents:
```
Delta encoded docs: [3, 2, 14, 9]
Freqs: [2, 7, 3, 4]
```
Now we can finally do the block encoding. The largest delta encoded document value is 14, which is represented with with 4 bits (`1110`) and the largest frequency value is 7 which can be represented using only 3 bits (`111`). This leads to the final block encoded values:

```
Delta encoded docs: [0011, 0010, 1110, 1001]
Freqs: [010, 111, 011, 100]
```
One thing to note here is that this example also shows how delta encoding docids can save space as well. Without delta encoding, we would have needed to represent the docs with 5 bits, as 28 is represented by `11100`. This means that delta encoding saved us 1 bit per doc in this case.

### Encoding partial block
In partial blocks, docids are still delta-encoded. The final compression is done by writing VInt (variable-length integer) instead of bit-packing.  


# Termdict Encoding
To search for a term, we need to locate its postings. Term dictionary fulfills that role of `term -> postings` lookup. Lucene and Tantivy have quite substantial differences in the term dictionary implementation. 

Conceptually the input to the process of building term dictionary looks like the following, 

```
# sorted by term
(term1, postings-metadata1)
(term2, postings-metadata2)
(term3, postings-metadata3)
...
```
where postings metadata contains the postings start offsets in the big postings file for this term along with other statistics like total number of docs and total frequencies. 

## Lucene's termdict
Lucene uses FST (Finite State Transducer) to encode terms. FST acts like a fast map from `byte[] -> byte[]`. There are multiple term dictionary implementations in Lucene.

### FSTPostingsFormat
This directly encodes all (term, postings-metadata) with the FST. At search time, FST is required to be loaded in to the memory. 

### BlockTree terms dictionary
This is Lucene's default strategy (as of now, speaking for 9.x versions). It contains two components. First it uses FST to store valid term prefixes thus reducing overall entries in the FST. For each valid prefix, write the (suffix, postings-metadata) entries in on-disk blocks.  Blocks vary in length (number of terms) depending on the natural distribution of terms.


```
# sorted
abca
abcb
abcc
abda
abea
abfa
agaa
agab
```
The terms above result in the following FST

```
# FST
a*      ->  block1's offset
ab*     ->  block2's offset
abc*    ->  block3's offset
``` 

Here is the logical view.
```
               ┌─────┐
    ┌──────────┤ FST ├──────────┐
    │          └──┬──┘          │
    │             │             │
    │             │             │
    ▼             ▼             ▼
 ┌────┐        ┌────┐        ┌─────┐
 │ a* │        │ ab*│        │ abc*│
 └────┘        └────┘        └─────┘
```

And the blocks logically contain (though they are suffix delta encoded):
```
        Block 1
 ┌──────────────────────────┐
 │                          │
 │ ┌────┐ ┌──────┐ ┌──────┐ │
 │ │ ab*│ │ agaa │ │ agab │ │
 │ └────┘ └──────┘ └──────┘ │
 │                          │
 └──────────────────────────┘
        Block 2
 ┌───────────────────────────────────┐
 │                                   │
 │ ┌────┐ ┌──────┐ ┌──────┐ ┌──────┐ │
 │ │abc*│ │ abda │ │ abea │ │ abfa │ │
 │ └────┘ └──────┘ └──────┘ └──────┘ │
 │                                   │
 └───────────────────────────────────┘
        Block 3
 ┌──────────────────────────┐
 │                          │
 │ ┌────┐ ┌──────┐ ┌──────┐ │
 │ │abca│ │ abcb │ │ abcc │ │
 │ └────┘ └──────┘ └──────┘ │
 │                          │
 └──────────────────────────┘
```
**Note:**  the encodings of the blocks have tons of details. You can learn more at [Lucene90BlockTreeTermsWriter](https://lucene.apache.org/core/9_7_0/core/org/apache/lucene/codecs/lucene90/blocktree/Lucene90BlockTreeTermsWriter.html)


This greatly reduces the memory footprint of the FST as well as the size of the resulting FST. At the search time, the prefix dictionary needs to be loaded into memory and the blocks can remain on disk. However, because the FST doesn't encode all terms so it can't tell if a term exist or not without going through the full FST + linear scan of the blocks.

## tantivy TermDictionary

Tantivy's term dictionary has two components. An FST that encodes `term -> term_ordinal (u64)` where term ordinal is the index of the term in the sorted order. The `TermInfoStore` maps the ordinal to the postings metadata. Conceptually, `TermInfoStore` is just a big vector of postings metadata ordered by the term ordinal. Internally, it applies additional compression but still offers random access. 

### TermInfoStore encodings

```


                                 │
        Metadata Section         │                  Blocks
  ┌───┬───┬──────────────┬───┬───┼───────────┬──────────────────┬─────────┐
  │   │   │              │   │   │           │                  │         │
  │   │   │              │   │   │           │                  │         │
  │ 1 │   │   ... ...    │n-1│ n │  block 1  │     ... ...      │ block n │
  │   │   │              │   │   │           │                  │         │
  └───┴───┴──────────────┴───┴───┼───────────┴──────────────────┴─────────┘
                                 │
        n fix-sized record       │
                                 │
```


The metadata record contains all information needed to decode the corresponding block. 

```rust
struct TermInfoBlockMeta {
    offset: u64,
    ref_term_info: TermInfo,
    doc_freq_nbits: u8,
    postings_offset_nbits: u8,
    positions_offset_nbits: u8,
}

pub struct TermInfo {
    /// Number of documents in the segment containing the term
    pub doc_freq: u32,
    /// Byte range of the posting list within the postings (`.idx`) file.
    pub postings_range: Range<usize>,
    /// Byte range of the positions of this terms in the positions (`.pos`) file.
    pub positions_range: Range<usize>,
}
```
* offset: the start offset of the data block in the block section
* ref_term_info: the reference `TermInfo` on top of which the delta is applied
* *_nbits: the bit-width used to bit-unpack freq and postings/position offsets in the data block.

At search time, both FST and the `TermInfoStore` are loaded into memory. To search for a term, it first consults the FST to get back the term ordinal if it exists. Note that here the FST contains all the terms so the lookup process can tell if a term does not exist. The term ordinal is used to determine which metadata record and that terms relative offset within the data block by simply modulo the (fixed) block size. Then it decodes the metadata record which helps to locate the data block and decode the `TermInfo` (postings metadata).
