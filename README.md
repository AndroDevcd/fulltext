# fulltext

An in-process full text index for [Sharp](https://github.com/AndroDevcd/Sharp): documents with an id and fields go in,
ranked hits come out. A port of [MiniSearch](https://github.com/lucaong/minisearch) 7.2.0 (MIT): the same tokenizer,
the same radix tree as the inverted index, the same BM25+ scoring with the same parameters, the same prefix and fuzzy
matching, the same combination of terms and queries, the same order of results, the same JSON form of a saved index.
Written entirely in Sharp, no native code.

## Install

```
hone install github.com/androdevcd/fulltext
```

```
import ( fulltext )
```

(`std.data` is imported as usual for `json_value`.) Needs Sharp 0.8.0 or newer.

## Use

```
import ( std.io, std.data, fulltext )

def main() {
    index := fulltext.index {
        field("title").weight(2); field("body"); field("tags");          // the fields that are searched; a match in the title counts double
        stored("title", "url");                                         // handed back with the hits
        stop_words(fulltext.english());                                 // optional
    };
    index.add(1, fulltext.document({ "title": "The quick brown fox", "body": "A fox jumps over the lazy dog", "url": "/fox" }));
    index.add(2, fulltext.document({ "title": "Foxes of the north", "body": "Arctic foxes change their coat in winter", "url": "/north" }));
    index.add(3, fulltext.document({ "title": "Lazy afternoons", "body": "The dog sleeps in the sun", "url": "/lazy" }));

    foreach(h in index.search("fox").prefix().hits()) {                       // fox, and the terms it starts: foxes
        println(h.id() + " " + h.stored("title") + " " + io_strings.fixed_to_string(h.score(), 3));
    }
    println(index.search("quick fox").hits().size());                        // 1: every term must match
    println(index.search("quick fox").any_term().prefix().hits().size());    // 2: any term is enough
    println(index.search("lasy").fuzzy(0.2).fields("body").ids().at(0));     // 1: one edit away from lazy, in the body
    println(index.suggest("fo").at(0).text());                               // fox

    saved := json_writer.to_compact(index.to_json());
    again := fulltext.load(saved) { field("title").weight(2); field("body"); field("tags"); stored("title", "url"); stop_words(fulltext.english()); };
    println(again.search("dog").ids().size());                               // 2
    again.discard(3);
    again.replace(1, fulltext.document({ "title": "The quick red fox", "body": "...", "url": "/fox" }));
    println(again.search("dog").ids().size());                               // 0
    again.vacuum();
}
```

```
1 The quick brown fox 4.256
2 Foxes of the north 1.425
1
2
1
fox
2
0
```

A document is a `json_value` object (`fulltext.document(map)` makes one from texts; a class with `@json` gives one with
`to_json_value()`). `index.add(document)` takes the id from the document's `id` member (`id_field("key")` in the builder
names another); `index.add(id, document)` gives it. Ids are texts; `add(42, ...)` stores "42", and `hit.id_number()`
gives the number back.

**The builder block** may say: `field("name")` (`.weight(n)`), `stored("a", "b")`, `id_field("key")`,
`stop_words(list)`, `stem { it -> ... }` (a closure from a term to what is indexed, `""` drops it), `expand { it -> ... }`
(one term to a list), `tokenizer { it -> ... }` (a text to its terms, in place of the default), `keep_case()`,
`auto_vacuum(false)` or `auto_vacuum(20, 0.1)`, `on_warning { it -> ... }`.

**A search** is chained: `index.search(text)` then any of `.fields("title", "body")`, `.boost("title", 2)`,
`.boost_document { id, term, stored -> ... }`, `.filter { it.stored("lang") == "en" }`, `.prefix()`, `.prefix_last()`,
`.fuzzy()` (a fifth of the term's length), `.fuzzy(2)` (edits), `.fuzzy(0.3)` (a fraction), `.max_fuzzy(6)`, `.all_terms()`
(the default), `.any_term()`, `.and_not()`, `.weights(fuzzy, prefix)`, `.bm25(k, b, d)`; then `.hits()`, `.first()`,
`.ids()`, `.count()` or `.suggestions()`. A `hit` has `id()`, `score()`, `terms()` (the document's terms that matched),
`query_terms()`, `fields_of(term)`, `stored(name)`, `stored_fields()`. The defaults of every search are
`index.defaults()`, of every suggest `index.suggest_defaults()`, written the same way: `index.defaults().fuzzy(0.2);`.

**Queries combine:** `fulltext.all_of(a, b)`, `any_of(a, b)`, `except(a, b)` (a but not b), `group(a, b)` (combined
the way the search says), `everything()`; each part is `fulltext.text("...")` with settings of its own, which hold
for what is below it:

```
index.search(fulltext.all_of(fulltext.text("zen"), fulltext.any_of(fulltext.text("motorcycle"), fulltext.text("archery")))).hits();
index.search(fulltext.except(fulltext.everything(), fulltext.text("draft"))).filter({ it -> (bool) return it.stored("lang") == "en"; }).hits();
```

**Scoring** is MiniSearch's: for every matched term BM25+ (k 1.2, b 0.7, d 0.5: a term that is rare in the index and
frequent in a short field scores high) times the field's weight, the document's boost and what the match is worth (an
exact match 1, a prefix match 0.375 and a fuzzy match 0.45, both less the further the matched term is from the query's),
the sum times the number of query terms matched. Hits of equal score keep MiniSearch's order.

**Changing documents:** `discard(id)` takes a document out of the hits at once and leaves its terms to the next
`vacuum()` (done by itself after 20 discards that are a tenth of the documents); `replace(id, document)` is discard and
add; `remove(id, document)` cleans the terms out at once (the document must be the one that was added, else a warning per
changed term goes to `on_warning`, the console by default); `remove_all()` empties the index.

**Saving:** `index.to_json()` is a `json_value` in MiniSearch's form (serializationVersion 2, ids as texts);
`fulltext.load(saved) { ...the same fields... }` reads it back, and reads MiniSearch's own JSON (versions 1 and 2).

**The default tokenizer** splits where there is a space, a line end or punctuation (Unicode categories Z and P; a tab
or a symbol such as `+` does not split) and puts terms in lower case with the full Unicode mapping, so "София" is found
by "софия". `fulltext.tokenize(text)` is that tokenizer alone.

**Speed.** Ten thousand documents of three title words and ten body words from a vocabulary of 32 words (the test
`a search over ten thousand short documents`, built with `-O`, on a desktop PC): a search of one rare word takes about
10 microseconds; a search of two common words that both match a third of the documents (1,076 hits, every one scored
and sorted) about 3 milliseconds, with prefix and fuzzy 0.2 about the same. Indexing the ten thousand takes about 90
milliseconds. Without `-O` the times are about half as good again.

## Tests

```
sharpc -P <this folder> -tests -run
```

29 tests in the groups `fulltext.tree`, `fulltext.documents`, `fulltext.searching`, `fulltext.ranking` and
`fulltext.saving`. They are MiniSearch's own suite (`src/MiniSearch.test.js`, `src/SearchableMap/SearchableMap.test.js`),
one test per section with its cases as named rows: 127 of its 165 cases are here and pass, among them every ranking
case (the movie and song sets, order checked exactly) and the match-data cases, which check the order terms are found
in. The 38 cases without a counterpart are about what is not here (below): the JavaScript-only options
(`extractField`, `stringifyField`, per-field `tokenize` / `processTerm`, search-time `tokenize` / `processTerm`,
function-valued `prefix` / `fuzzy` / `boostTerm`, `getDefault`, subclassing `loadJS`), the asynchronous functions
(`addAllAsync`, `loadJSONAsync`, the vacuum queue), and checks the type system makes needless (a key that is not a
text, `removeAll(null)`, an unknown combinator, `loadJSON` without options). The movie set and the version 1 index of
the suite are in `tests/data/` with MiniSearch's notice.

## What is not here

- **Terms combine with AND by default** (`any_term()` for OR); MiniSearch's default is OR. Everything else about
  combining is the same, including that `suggest()` requires every term and takes the last as a prefix.
- **One term pipeline for all fields:** lower case, stop words, `stem`, `expand`, in that order, for documents and
  queries alike. MiniSearch lets `tokenize` and `processTerm` differ per field and per search; here a search cannot
  bring its own tokenizer or term processing, and `prefix`, `fuzzy` and the term boost cannot be functions of the term
  (`prefix_last()` covers the one function MiniSearch itself uses).
- **No `extractField` / `stringifyField`:** a document is a `json_value` object; a field's value is read as a text (a
  number or boolean as written, an array joined with commas, an object as JSON). Nested paths such as `author.name` are
  not read; put the value in a member of its own.
- **Ids are texts.** MiniSearch keeps the id as it was (a number stays a number).
- **Vacuuming is synchronous:** `vacuum()` runs to the end, the automatic one too; there are no batches, no waits, no
  queue, no `isVacuuming`. `addAllAsync` and `loadJSONAsync` have no counterpart.
- **No stemmer is included**, only the hook (`stem`), and the English stop word list (Snowball's 174 words) is the only
  one.
- **Edits are counted in characters** (code points); MiniSearch counts UTF-16 units, which differs only for characters
  outside the Basic Multilingual Plane (emoji).
- Not thread safe: use one index per thread, or your own lock.

## License

Apache 2.0, see LICENSE. The port is of MiniSearch, Copyright 2022 Luca Ongaro, MIT License: the notice is in NOTICE
and travels with the package; the test data from MiniSearch's suite in `tests/data/` carries it too.
