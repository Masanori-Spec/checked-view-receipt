# CheckedViewReceipt

[配布ZIPをダウンロード](./CheckedViewReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline compatibility and minimum-edit receipt workbench for Java Collections.checkedList and checkedMap on fixed synthetic backing collections. A checked wrapper validates writes through the wrapper; it does not retroactively sanitize pre-existing values or prevent modifications through another raw backing alias. A typed read can fail later, while a checked bulk operation may reject before any write and a replaceAll may leave earlier replacements intact. Compare these externally observable outcomes before changing legacy collection code.

## Start

Linux, Python 3.12 standard library, OpenJDK **21.0.13.1**. The bundled fixed Java probe runs in source-file mode. No packages, network, real application data, arbitrary callbacks or supplied Java code; fixed synthetic objects only. Untested runtime/platform returns HOLD.

    python3 -B checked_view.py plan examples/01-checked-versus-raw-list-add.json --out receipt.json --export replay
    python3 -B checked_view.py check examples/01-checked-versus-raw-list-add.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir replay-check

New paths only. Successful plans export exact fixed Java source, standalone replay, recipe, trace, observations and final canonical-state bytes/evidence. Check recomputes equality, not a signature. Exit 0 match/repair (replay: modeled observations match, including API exceptions), 2 input/output/receipt invalid, 3 HOLD. Require hard status/result observations for operations whose success matters; matched expected exceptions can continue.

## Bounded data and operations

63 complete synthetic examples. Version 1 contract: 1–12 steps, each old operation plus 1–5 candidate choices (first is baseline); 1–4 fixtures; 1–60 views (at least one hard old/candidate, optional soft). A fixture has list_seed (≤6 IDs), map_seed (≤6 ordered [key,value] pairs), list_batch (≤4 IDs or null), map_batch (≤4 ordered pairs or null). Duplicate map source keys replace values, retain first insertion order. Types: ID0=null, 1 String "a", 2 String "b", 3 Integer(1), 4 Integer(2), 5 Long(1), 6 Double(1.0), 7 Boolean.TRUE, 8 String "c". Numeric wrapper classes are distinct values. Backings are ArrayList and LinkedHashMap; checked list element type Number, map key String and map value Number. Null insertion is allowed by these backings. Initial raw seeds may intentionally include incompatible values; wrapping doesn't sanitize them. Non-null fixed batch contents or null batch; no arbitrary collections.

Policy {"op":"l_set","index":1,"key":0,"value":3,"extra":0}. Index -1..12; other coordinates 0..8; unused coordinates 0. 
- List l_add/l_add_at/l_set/l_add_all/l_add_all_at/l_get/l_get_typed/l_contains/l_remove_at/l_remove_value; lr_add/lr_set/lr_add_all call the corresponding direct raw backing operations. l_get uses raw checked-view read; l_get_typed uses actual List<Number> retrieval (cast). 
- l_it_add/l_it_set use a fresh checked ListIterator at index (set calls next first). l_sub_add/l_sub_set/l_sub_add_all use fresh checked subList(0,min(2,size)); set index relative, add at end. No stale iterators or held sublists across structural changes.
- l_replace_all uses actual checked replaceAll with fixed deterministic callback returning value when current element ID equals key, otherwise extra.
- Map m_put/m_put_all/m_get/m_get_typed/m_contains/m_remove/m_put_if_absent/m_replace and m_replace_pair (old candidate in value, new in extra); mr_put/mr_put_all use direct raw backing. m_get_typed casts the result to Number, not key.
- m_entry_set and m_entry_array_set use an actual checked entrySet iterator or entrySet.toArray entry for the given key, then setValue; missing keys return explicit missing without mutating. m_replace_all uses a fixed callback returning value for matching key ID, otherwise extra.
- reset re-creates both fixed collections and checked views from seed; noop retains both.

## Evidence and limits

Each stage compares actual backing list and map entries against their checked view, ordered positions, map presence/lookups of all nine IDs, return values/exception class and callback calls (list input ID or map [key,value] before each replacement). Derived from native-validated views: incompatible list positions and map key/value IDs, changed backing states, counts. ArrayList/LinkedHashMap stable observable order only. A checked view read without a compiler-inserted cast can produce a pre-existing incompatible object; typed read can throw ClassCastException. Bulk rejection, partial replacement, type-vs-index precedence and entry-array wrappers are empirically measured on the pinned JVM. Fixed callback results can cause ClassCastException after earlier updates; no arbitrary callback, side effect, concurrency, stale-view lifetime or general type-safety guarantee.

Production mutable list/map model, independent immutable tuple/fixed map-slot+insertion-order model and real JVM observations are compared. Independent optimizer tests enumerate all permitted vectors. Planner minimizes edited sites, then changed listed views (soft included), then lexicographic vector; complete same-depth proof required. 10,000 candidate cap; unsupported runtime, discrepancy, limit or infeasible → HOLD with no selected export. No automatic editing of real programs.

Primary references: [Java SE 21 Collections](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html) (checkedCollection, checkedList, checkedMap), [List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html), [ListIterator](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ListIterator.html), [Map](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html). The documented dynamic type guarantee assumes correctly typed initial contents and all subsequent access through the checked view(s). Null is permitted when backing permits. This tool explicitly contrasts pre-existing/alias pollution with checked write rejection. It is a synthetic compatibility diagnostic, not a security control or application-level type verifier. Bulk prevalidation and partial operations are runtime/backing-specific observations, not universal atomicity guarantees.

Different from ListFactoryReceipt (factory alias/mutability), ArrayCopyReceipt (array assignment), MapUpdateReceipt (map callbacks), RangeViewReceipt (range propagation): focus on the boundary of dynamic checked collection wrappers, including read type casts and raw aliases. No universal novelty or market demand claimed.

## Reproduce

    python3 -B tests/oracle.py
    mkdir verification-local
    for s in 0 1 2 3; do python3 -B tests/matrix.py --shard "$s" > verification-local/matrix-"$s".json; done
    python3 -B tests/matrix_merge.py verification-local
    python3 -B tests/release.py

Compare included verification reports. MIT; inherited framework notices retained.
