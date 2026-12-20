# Hash, Struct, OpenStruct, Data, and CRStruct

Five ways to hold named values in Ruby,
checked live on Ruby 4.0.7 against CRStruct
2.0.261219. They differ less in what they
hold than in three questions: when is the
set of names decided, can a value change
after it's set, and where do the values
actually live?

## Under the hood

Only two of the five use a Hash.

- **Hash** is the Hash: an ordered hash
  table, insertion order preserved, keys of
  any type. Everything else here restricts
  keys to method names.
- **OpenStruct** keeps a `@table` Hash, plus
  a singleton getter and setter per key that
  read and write that table. Deleting a
  field removes both the entry and the
  methods.
- **Struct** has no Hash and no instance
  variables. Members live on the class, and
  each instance holds its values in fixed
  C-level slots, more like an Array with
  named indexes. That's why `s[0]`, `s[:a]`,
  and `s.a` are three doors to one slot.
- **Data** is built the same way: members on
  the class, fixed slots, no Hash. The
  difference is policy, not storage. The
  instance is frozen at birth, there are no
  setters, and every member is required.
- **CRStruct** has no Hash, no slots, and,
  for `Open`, no instance variables at all.
  Setting `s.a = 1` defines a singleton
  method `a` whose closure captures the
  value, so the method *is* the storage.
  `each` recovers the attributes by listing
  singleton methods, sorted. `Registered`
  adds one instance variable, the frozen
  `@keys` array. A Hash appears only in
  transit, when you call `each.to_h` or when
  Marshal and YAML carry the attributes out.

That last design is the trick worth noticing.
Because an attribute is a method, one
`respond_to?` check gives CRStruct write-once
and protection for existing public methods at
the same time. OpenStruct needs a table and
method bookkeeping to do less.

## The comparison

| | Names decided | Change a value | Missing name |
| --- | --- | --- | --- |
| Hash | anytime | yes, and delete | `[]` nil, `fetch` raises |
| Struct | at class definition | yes | unset is nil |
| OpenStruct | anytime | yes, and delete | read gives nil |
| Data | at class definition | never | construction raises |
| CRStruct::Open | anytime, once each | never | NoMethodError |
| CRStruct::Registered | at construction | never | KeyError to add |

A few consequences follow from that table.

**Filling in gradually.** Data wants every
member at construction, so a record assembled
in stages doesn't fit it. Struct allows
stages but can't tell "not set yet" from
"set to nil", and nothing stops a later stage
from overwriting an earlier one. CRStruct is
the only one built for exactly that shape:
each attribute may arrive when it's ready,
`respond_to?` says whether it has arrived,
and once it's there it stays. A typo that
would clobber a value raises `FrozenError`
instead.

**Typos.** Hash, OpenStruct, and
CRStruct::Open will happily accept a
misspelled name, though CRStruct at least
won't let the misspelling overwrite anything.
Struct, Data, and `Registered` reject unknown
names, with `Registered` unusual in that its
schema belongs to the instance rather than
the class. Two Registered structs can have
different keys without defining two classes,
which is convenient and also means the class
tells you nothing about the shape.

**Value semantics.** Hash, Struct, OpenStruct,
and Data all compare by value, work as Hash
keys by content, and print readably. Struct
and Data also support pattern matching through
`deconstruct_keys`, and Data adds `with` for
making a changed copy. CRStruct does none of
that: equality is identity, there's no `to_h`
(`each.to_h` is the door), no pattern
matching, and `inspect` shows no attributes.
For a write-once record that you pass around
and read, that may not matter. For anything
you'd put in a Set, compare in a test, or log,
it's the biggest practical gap.

**Immutability, honestly stated.** Data is
the only one immutable as a whole, and even
then only shallowly, since a frozen Data can
hold a mutable Array. CRStruct's write-once is
per attribute and equally shallow. Struct and
OpenStruct can be frozen after the fact, and
a Hash can too, but freezing is all-or-nothing
and the program has to remember to do it.

## Which one, when

- **Hash** when keys aren't known, aren't
  Symbols, or the data is really a map.
- **Data** for a fixed record you can build
  all at once. It's the modern default, and
  Struct mostly remains for mutable records
  and older code.
- **Struct** for a fixed record that must
  change in place.
- **OpenStruct** rarely, these days: it's the
  most permissive of the five, and
  CRStruct::Open covers the honest use of it,
  a bag of attributes filled in as you go,
  without the silent overwrites.
- **CRStruct** when a record is assembled in
  stages and no stage should be able to revise
  another stage's work. `Registered` when the
  names are known up front but the values
  aren't, or when the schema varies per
  instance.

## Elsewhere on RubyGems

The field around CRStruct is crowded, but
almost everything falls into three camps.

**Finished at birth.** These are `Data`
alternatives, mostly older than `Data` itself
or adding types on top of it. [dry-struct] is
the giant, with typed attributes, coercion,
and four runtime dependencies.
[immutable-struct], [values], and
[value_semantics] are the lighter value-object
gems, and Sorbet's `T::Struct` and
`T::ImmutableStruct` cover the typed end.
Newer gems like [structure] and [lean_struct]
build on `Data` or `Struct` and add validation.
All of them want the whole record at
construction, and all of them give you value
equality.

**OpenStruct, but faster or nested.**
[recursive-open-struct] turns nested hashes
into nested structs, while [hashugar],
[fast_open_struct], and [classy_struct] chase
performance. Much of that camp hasn't been
touched in a decade. The interesting exception
is [closed_struct], which takes a Hash and
gives back something immutable that only
responds to the keys it was given. It's the
closest in spirit, but the Hash has to be
complete first, so there's no filling in
stages.

**Write-once attributes.** [setonce] is
literally `attr_accessor`, but the attribute
can only be set once. [attr_immutable] even
hides the value in a closure, the same trick
CRStruct uses, though it applies to attributes
you declare on your own class rather than a
struct you fill in. [quiescent] does assign-once
constants that lock on first read.

So the pieces exist separately: write-once at
the attribute level, immutability at the
whole-record level. CRStruct's corner is the
middle, an open or registered struct filled in
one attribute at a time, each attribute locking
as it lands, with no Hash underneath.

[dry-struct]: https://rubygems.org/gems/dry-struct
[immutable-struct]: https://rubygems.org/gems/immutable-struct
[values]: https://rubygems.org/gems/values
[value_semantics]: https://rubygems.org/gems/value_semantics
[structure]: https://rubygems.org/gems/structure
[lean_struct]: https://rubygems.org/gems/lean_struct
[recursive-open-struct]: https://rubygems.org/gems/recursive-open-struct
[hashugar]: https://rubygems.org/gems/hashugar
[fast_open_struct]: https://rubygems.org/gems/fast_open_struct
[classy_struct]: https://rubygems.org/gems/classy_struct
[closed_struct]: https://rubygems.org/gems/closed_struct
[setonce]: https://rubygems.org/gems/setonce
[attr_immutable]: https://rubygems.org/gems/attr_immutable
[quiescent]: https://rubygems.org/gems/quiescent

The one-line version: Data is a record that's
finished when it's born, Struct is a record
that never finishes, and CRStruct is a record
that finishes one attribute at a time.
