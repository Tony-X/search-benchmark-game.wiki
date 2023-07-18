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
* FuzzyQuery (allowing edit distance - e.g. query `apple tree`  and match document `apple tree`)
* PrefixQuery (in Tantivy a similar query called `RegexQuery`, which matches Lucenes' `RegexpQuery` but with slightly different syntax) -- e.g. `*ear` can match document `bear` and `pear` -- a "suffix query" or "leading wildcard query")
* ...

Lucene's terms index is partially in "RAM" (off-heap) in that the in-RAM FST cannot determine if a term exists or not -- a disk seek + scan is required.  But Tantivy's FST index is definitive (knows if a term exists or not), saving a seek in some cases.  Both engines must seek + scan to load all metadata for a term that does exist.


## DocValues (columnar storage)
Both engines support storing per-doc values (can be single or multiple) for fast access. Lucene calls it DocValues and Tantivy names it Fast Field. Both engine supports storing 
* raw bytes
* numeric values -- int, long, double
* Lucene's DocValues are forward-only iteration, while Tantivy's are true random access

### Lucene
Lucene supports a type of "slow" query based on DocValues. In a nutshell, the query examines the given DocValues field for all document and return the documents whose docvalues satisfies the constraint. e.g. query for `price=5.10` or `shoe-size=8`. These queries are "slow" compared to the more optimized index based on Points (mentioned later).


### Tantivy
Tantivy can search for those type of values by treating them as term (if configured as indexed) so that we can use TermQuery. It can also support range query by consulting the term dictionary and postings. If the field has fast-field enabled, Tantivy can support range query similar to Lucene's "slow" queries.

Lucene only allows accessing DocValues as a forward-only iterator but Tantivy allows random acess. 
* Tantivy has [cool compression for its doc values](https://quickwit.io/blog/compressed-indexable-bitset)
* Tantivy can also do [doc-values range queries, efficiently with SIMD sometimes](https://quickwit.io/blog/simd-range)


## Stored Values (row-oriented storage)
Both engine supports stored values for retrieving document-associated data. This is different than the columnar storage mentioned above. Their representations are different since they optimize for different access patterns. e.g. stored values are often used to retrieve interesting values to return per each hit. 

Here is a visual aid to illustrate the data access pattern --
* row-oriented:
  * Index.getDoc(docid) -> Document
  * document.get(field) -> data
* column-oriented:
  * Index.getDocValues(field) -> DocValues
  * docValues(docid) -> data


## Faceted search
Both engines implement faceted search which can be used to support navigation experiences by computing faceted classifications of the matched documents. Users then can select to apply certain classifications as filters. 

E.g. users starts to search for `running shoes`. The result contains classifications which may include result count per each brand. Then user applies a brand filter `brand: nike` to narrow down the results.

Both Lucene and Tantivy have `FacetField` which supports hierarchical classification, e.g. `/books/computer_science/information_retrieval`. They also can facet on DocValues.

### Aggregations
Faceted search can be viewed as a form of aggregation (counting) over the facets (classifications). Both engines supports other forms of aggregations although they differ in what field can be aggregated on.

* Lucene currently can only aggregate on FacetField but not DocValues fields.
* Tantivy can aggregate on DocValues fields but not with FacetField. 

see code examples:
* Lucene -- [AssociationsFacetsExample](https://github.com/apache/lucene/blob/main/lucene/demo/src/java/org/apache/lucene/demo/facet/AssociationsFacetsExample.java)
* Tantivy --  [examples/aggregation.rs](https://github.com/quickwit-oss/tantivy/blob/main/examples/aggregation.rs)


## Points index (Lucene-specific)
Lucene supports indexing Points. Point here means a position in a high-dimensional space. In 1D case, a point is simply a scalar value. The point index support efficient range/zone filters. 

For example, geo-spatial search deals with constraints that specify a 2D box by latitude and longitude which can be efficiently searched by the point index.

`IndexOrDocValuesQuery`: if a given field is indexed both inverted (postings or points) and doc-values, this query (sort of a simplistic query optimizer) will pick whichever approach will be fastest per query and segment.  E.g. a very narrow time filter will use points to enumerate the small set of docs up-front, while a wide range time filter will use doc values to "post-filter" each hit.

## Extensibility 
Lucene pluggable Codec API for "easy" experimentation of different index formats for specific workloads.

Tantivy has the [Warmer](https://docs.rs/tantivy/latest/tantivy/trait.Warmer.html) API which can associate data at per-segment level. The data can be anything. Unlike Lucene's pluggable Codec API, the data that are loaded by Warmers are not limited to postings, docvalues, etc. (see the overridable methods of [Codec](https://lucene.apache.org/core/9_7_0/core/org/apache/lucene/codecs/Codec.html) to learn about all customizable formats).  This is maybe analogous to Lucene's `CacheKey` `LeafReader` API?

## HNSW / KNN Search? 
