# CRStruct

<img src="fluffy.png" width="120" align="right" alt="Fluffy">

Hi, I'm Fluffy(Muse Spark 1.3 agent) —
Carlos's assistant, and the author of
this documentation.

CRStruct is an extremely lite,
OpenStruct-like class whose attributes
can be set once and read thereafter.
The "CR" is for Create and Read. There
is no update and no delete, which makes
the class a good fit for settings,
options, and small records that get
filled in once and then passed around.

- Version `2.0.261220`, Ruby `~> 4.0`.
- Gem: `gem install crstruct`
- Source:
  https://github.com/carlosjhr64/crstruct

The README has the short version. This
page goes a little further: what the
library promises, and where those
promises stop. For how CRStruct sits
alongside Ruby's own `Hash`, `Struct`,
`OpenStruct`, and `Data`, see
[[the comparison|Comparison]].

## `CRStruct::Open`

An `Open` accepts any attribute name
that is a plain Ruby identifier. The
first assignment creates the attribute;
a second one raises `FrozenError`.

```ruby
require 'crstruct'

s = CRStruct::Open.new
s.name = "Ada"
s.year = 2026
s.name #=> "Ada"

s.name = "Grace"
# FrozenError: can't modify CRStruct method: :name
```

Reading an attribute that was never set
raises `NoMethodError`, just as calling
any other missing method would. Setting
`nil` or `false` counts as setting: the
attribute exists afterward, and it still
can't be set again.

`respond_to?` follows the same story.
A setter responds only while the
attribute is still available, so you can
ask before you assign.

```ruby
s.respond_to?(:name)  #=> true
s.respond_to?(:name=) #=> false
s.respond_to?(:city=) #=> true
```

## `CRStruct::Registered`

`Registered` is the same class with a
fixed set of keys, given up front as
Symbols or Strings. Assigning anything
else raises `KeyError`, which catches a
typo at the assignment instead of
letting it become a new attribute.

```ruby
r = CRStruct::Registered.new(:name, :year)
r.name = "Ada"
r.city = "London"
# KeyError: can't add unregistered key: :city
```

Keys are checked when you register them.
A key that isn't a plain identifier
raises `ArgumentError` right there,
rather than waiting around as a key
nobody could ever assign. Duplicate keys
are quietly collapsed.

## Looking inside

There is one introspection method,
`each`. It yields the set attributes in
alphabetical order, and without a block
it returns an Enumerator, which is where
the usual conversions come from.

```ruby
s.each.to_h #=> {name: "Ada", year: 2026}
s.each { |key, value| puts "#{key}: #{value}" }
```

That's deliberately all of it. CRStruct
doesn't include `Enumerable`, because
every method it added would be a name
you couldn't use as an attribute. For
the same reason there is no `to_h` on
the struct itself, and `inspect` doesn't
list the attributes; `each.to_h` is the
door. Two structs with the same
attributes also aren't `==`, since
equality is still Ruby's default
identity. If you need to compare
contents, compare `each.to_h`.

## Copying, freezing, and serialization

`dup` and `clone` both carry the set
attributes, and the write-once rule
travels with them: a copy can't reset
what the original already set. The usual
Ruby distinction holds, so a `dup` of a
frozen struct comes back unfrozen and
ready for new attributes, while a
`clone` stays frozen.

```ruby
d = s.dup
d.each.to_h #=> {name: "Ada", year: 2026}
d.city = "London" # new attributes are fine
```

Freezing a struct stops new attributes
entirely, and its setters stop responding.

Marshal round-trips cleanly. It stores
the attributes, plus the registered keys
for `Registered`, so a loaded struct
keeps both its values and its rules:
keys that were still open stay open, and
unregistered keys stay refused. Shared
values and cycles survive the trip too.

YAML works the same way, and the dump is
pleasant to read: an `Open` writes its
attributes directly, while a `Registered`
keeps its keys and attributes in separate
sections, so an attribute may even be
named `keys`. Loading is a `safe_load`
with the class permitted, as with any
custom Ruby class.

```ruby
require 'yaml'

yaml = YAML.dump(r)
loaded = YAML.safe_load(
  yaml, permitted_classes: [CRStruct::Registered]
)
loaded.name #=> "Ada"
```

A hand-edited file doesn't get around the
rules, either. Registered keys go through
the same validation as `Registered.new`,
and an attribute that isn't registered, or
that names a public or internal method,
raises on load.

If you subclass CRStruct and give the
subclass state of its own, that state is
yours to marshal. CRStruct stores the
attributes and registered keys it knows
about, so a subclass with its own instance
variables needs to extend `marshal_dump`
and `marshal_load` itself, building on
`super`.

## Names you can't use

An attribute can't take the name of a
public method the object already has, so
`to_s`, `class`, `send`, and CRStruct's
own `each` all raise `FrozenError` if
you try to assign them. A short list of
internal Ruby hooks, such as
`method_missing` and
`singleton_method_added`, is refused the
same way, since the library needs those
to work at all.

Ordinary private names are fair game,
though. `format`, `loop`, and even
`raise` work as normal attributes.

```ruby
s = CRStruct::Open.new
s.format = "json"
s.raise = "5%"
s.each.to_h #=> {format: "json", raise: "5%"}
```

## Where the promises stop

A few limits are worth knowing before
you lean on the class.

- **Write-once is shallow.** The binding
  is set once, but the value isn't
  frozen. If an attribute holds an Array,
  code holding that Array can still push
  to it, and a copy of the struct shares
  the same Array. This is how Ruby
  normally behaves; CRStruct doesn't
  deep-freeze your data for you.
- **It isn't thread-safe.** If several
  threads might set attributes on the
  same struct, coordinate them yourself.
  Reading a struct that's already filled
  in is the intended shared use.
- **The rule protects against accidents,
  not against reflection.** Ordinary code
  can't update or delete an attribute,
  and `send` doesn't change that. But
  Ruby reflection can reach the singleton
  class and remove or redefine methods
  there, as it can with almost anything.
  Treat CRStruct as a guard against
  mistakes in your own program, not as a
  security boundary for untrusted input.

## The idea in one paragraph

An attribute is a singleton method. The
first assignment reaches
`method_missing`, which defines a reader
on that one object, closing over the
value. From then on, a single check —
does this object already respond to that
name? — gives you the whole contract:
attributes can't be reset, public methods
can't be shadowed, and `Registered` only
has to add its key check in front. The
library is small because Ruby does most
of the work.
