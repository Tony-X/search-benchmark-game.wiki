# Goal
This wiki tries to evaluate from an end-user's perspective about what Lucene and Tantivy are capable of. 

# Disclaimer
* This does not aim to be exhaustive but to focus on some common use cases. 
* I am influenced by my own experience so I could be (almost 100%) biased in terms of what the "common use cases" are. So feel free to open issues to discuss how Lucene and Tantivy would work for a use case that you know well and highlight the similarity and differences. 
* This is a point-in-time evaluation (2023/07/06). Both engines are still evolving quickly. 

# Comparison
## Full Text Search
Both engines support full text search and implement BM25 as the default relevance function. Since Tantivy was heavily inspired by Lucene, the mechanism that are implemented in both engines for tokenizing text is similar. There are pluggable tokenizers for various languages available and users can build their own for special needs. The invert index supports the common tasks such as 
* TermQuery (search by single term)
* BooleanQuery (boolean combination of terms)
* PhraseQuery (searching terms with adjacency requirement)
* FuzzyQuery (allowing edit distance - e.g. query `aple tree`  and match document `apple tree`)
* PrefixQuery (in Tantivy a similar construct called RegexQuery) -- e.g. `*ear` can match document `bear` and `pear`)
* ...


## DocValues (columnar storage)
Both engines support storing per-doc values (can be single or multiple) for fast access. Lucene calls it DocValues and Tantivy names it Fast Field. Both engine supports storing 
* raw bytes
* numeric values -- int, long, double

### Lucene
Lucene supports a type of "slow" query based on DocValues. In a nutshell, the query examines the given DocValues field for all document and return the documents whose docvalues satisfies the constraint. e.g. query for `price=5.10` or `shoe-size=8`. These queries are "slow" compared to the more optimized index based on Points (mentioned later in the wiki).

* 2phase iteration, so e.g. queries like "phrase query" +required +terms are optimized by first finding docs that have all four terms, THEN checking positions to see if "phrase" and "query" are adjacent
* Dimensional points / geo-spatial search?
* `IndexOrDocValuesQuery`: if a given field is indexed both inverted and doc-values, this query (sort of a simplistic query optimizer) will pick whichever approach will be fastest per query and segment.  E.g. a very narrow time filter will use points to enumerate the small set of docs up-front, while a wide range time filter will use doc values to "post-filter" each hit.
* Pluggable Codec API for "easy" experimentation of different index formats

### Tantivy
Tantivy can search for those type of values by treating them as term (if configured as indexed) so that we can use TermQuery. It can also support range query by consulting the term dictionary and postings. If the field has fast-field enabled, Tantivy can support range query similar to Lucene's "slow" queries.

* Tantivy has [cool compression for its doc values](https://quickwit.io/blog/compressed-indexable-bitset)
* Tantivy can also do [doc-values range queries, efficiently with SIMD sometimes](https://quickwit.io/blog/simd-range)


  