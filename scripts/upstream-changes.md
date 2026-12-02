# Upstream changes downstream could use

Each sync adds a section, newest first. It lists upstream ty changes that
[openrewrite/ty-types](https://github.com/openrewrite/ty-types) could adopt, and
through it the Python type mapper in
[openrewrite/rewrite](https://github.com/openrewrite/rewrite)
(`rewrite-python/rewrite/src/rewrite/python/type_mapping.py`).

## Ruff upstream main, 2026-12-02

ruff `e513ae9748` → `d68383b0fd`. ty-types `main` pins the widening based on
`e513ae9748`.

### Type attribution

- `Bindings::evaluate_known_cases` in `types/call/bind.rs` infers the tuple
    returned by `struct.unpack_from` from a literal format string. For example,
    `unpack_from("<QQ", buf, 0)` produces `tuple[int, int]`.
    [#31230](https://github.com/astral-sh/ruff/pull/31230)
- `synthesize_typed_dict_get` in `types/class/typed_dict.rs` groups keys with
    the same field type and requiredness. A union of keys within one group can
    select its precise overload. ty-types already exports ty's inferred
    `ExprCall` type.
    [#30897](https://github.com/astral-sh/ruff/pull/30897)
- For `unpack_from`, `Collector::build_call_signature` upcasts the function
    before binding it. That loses the `FunctionLiteral` identity used by
    `evaluate_known_cases`. The mapper's `_get_return_type` prefers the signature
    return type over the `ExprCall` type, so retaining that identity would let
    the mapper use the precise tuple there too.
- `TypeRelationChecker::check_type_pair` in `types/relation.rs` preserves
    `NewType` as the `Self` receiver in structural protocol checks and keeps
    `Tag & ~Hashable` reachable for `Tag = NewType("Tag", object)`.
    `Type::splits_literals` in `types/set_theoretic/builder.rs` preserves string
    and bytes literals outside a sequence's element type.
    [#31211](https://github.com/astral-sh/ruff/pull/31211),
    [#31232](https://github.com/astral-sh/ruff/pull/31232),
    [#30996](https://github.com/astral-sh/ruff/pull/30996)
- Generated dataclass methods preserve `Never` fields through
    `StaticClassLiteral::own_generated_member` in `types/class/static_literal.rs`.
    In `types/call/ambiguous.rs`,
    `AmbiguousReturnMerger::merge_structure` preserves attrs converter metadata
    when overloads disagree on the default type.
    [#31135](https://github.com/astral-sh/ruff/pull/31135),
    [#31131](https://github.com/astral-sh/ruff/pull/31131)
- `EnumClassLiteral::value_type` in `types/enums.rs` resolves values on demand,
    including recursive `_value_` annotations. ty-types could use it to expose
    the value's type on an `enumLiteral` descriptor for the mapper.
    [#30765](https://github.com/astral-sh/ruff/pull/30765)
- `add_mismatched_name_fix` in `types/diagnostic.rs` adds a replacement edit for
    mismatched factory names in definitions such as `TypeVar`, `NewType`, and
    functional `TypedDict`. A downstream diagnostic integration could consume
    the fix attached to the diagnostic.
    [#30628](https://github.com/astral-sh/ruff/pull/30628)

### Rust API compatibility

- `qualified_name_components_from_scope` in `types/display.rs` takes a `ScopeId`.
    ty-types must pass `definition.scope(db)` in `Collector::qualified_name_of`
    and the `NewTypeInstance` arm of `TypeRegistry::build_descriptor`.
    [#30628](https://github.com/astral-sh/ruff/pull/30628)
- `EnumClassLiteral::member_names(db)` returns a set reference. Iterate it with
    `.iter()` and look up value types with `value_type(db, name)`.
    [#30765](https://github.com/astral-sh/ruff/pull/30765)
- `fix_all_diagnostics` and `suppress_all_diagnostics` in `fixes.rs` return
    `FixAllResult`. After `Fixed { count, errors }`, callers recheck the project
    for remaining diagnostics.
    [#31145](https://github.com/astral-sh/ruff/pull/31145)

The widening script reports the same 16 inaccessible signature types as the
previous sync. For example, `BoundSuperType::try_call_dunder_get_on_attribute`
in `types/bound_super.rs` exposes private `ResolvedMember` and
`MemberLookupError`. The ty-types compile check passes with the two scope calls
updated.

## ty 0.0.92 → 0.0.114

ruff `e139fbd6e8` → `e513ae9748`. ty-types `main` builds against the first.

No `Type`, `KnownInstanceType`, `SpecialFormType` or `TypeVarKind` variant was
added, so ty-types needs no new descriptor kind.

### Worth adopting in ty-types

**Reaching definitions.** `SemanticModel::reaching_definitions`
([#29685](https://github.com/astral-sh/ruff/pull/29685)) returns the definitions
that may supply a name's value at one use, and
`SemanticModel::definitions_for_module_global`
([#28329](https://github.com/astral-sh/ruff/pull/28329)) those of a module global
at the end of the module. Both drop bindings in branches ty can tell never run,
such as a `sys.platform` check for another platform. `identifies_all_bindings()`
separates a name bound only by its definitions from a builtin or a bare
`x: int` declaration.

- ty-types: `Collector::binding_info` gets one candidate per branch from
    `definitions_for_name`, unfiltered by reachability, and picks one by comparing
    each candidate's type with the binding in scope. Reaching definitions answer a
    local name outright. For an imported name, `definitions_for_module_global` on
    the target module gives the live branch.
- rewrite-python: `_binding_owner` ignores a name the file binds twice
    (`_writes_a_rebound_name`), since the reported binding is the scope's first. A
    `BindingInfo` built from the definitions that reach the use would cover
    rebound names too.

**Enum member values.** `EnumClassLiteral::value_type` gives a member's value
type, and since [#30548](https://github.com/astral-sh/ruff/pull/30548) an
`auto()` member follows the member before it (`Y = auto()` after `X = 1` is
`Literal[2]`, no longer an alias of `X`).

- ty-types: `enumLiteral` names the member but not its value. A `valueType`
    would let a client read the value without a `.value` expression to attribute.

### Arrives without a ty-types change

These change the types ty-types already reports.

- attrs constructors follow more of attrs' rules. Private fields drop the leading
    underscore ([#30824](https://github.com/astral-sh/ruff/pull/30824)),
    converters set the parameter type
    ([#30959](https://github.com/astral-sh/ruff/pull/30959)), and validators,
    decorated defaults, `__attrs_init__` and `__attrs_attrs__` are understood
    ([#30839](https://github.com/astral-sh/ruff/pull/30839),
    [#30872](https://github.com/astral-sh/ruff/pull/30872),
    [#30852](https://github.com/astral-sh/ruff/pull/30852),
    [#30958](https://github.com/astral-sh/ruff/pull/30958)). rewrite-python takes
    a call's parameter names and types from its `callSignature`.
- A call solves its type variables from a generic `TypedDict` argument, so
    `get_value(item)` with `item: Item[int]` is `int`, no longer `Unknown`
    ([#29903](https://github.com/astral-sh/ruff/pull/29903)).
- A bare `Final` or `ClassVar` takes its type from the initializer, so
    `header: ClassVar = bytes.fromhex("fd")` reads as `bytes`
    ([#30293](https://github.com/astral-sh/ruff/pull/30293)). A subclass's bare
    `ClassVar` keeps the type the base declares
    ([#30396](https://github.com/astral-sh/ruff/pull/30396)).
- Pydantic settings models honour `extra`
    ([#29902](https://github.com/astral-sh/ruff/pull/29902)). Django models
    accept a `ForeignKey` or `OneToOneField` primary key
    ([#29785](https://github.com/astral-sh/ruff/pull/29785)) and abstract models
    ([#29744](https://github.com/astral-sh/ruff/pull/29744)).
- `value in ("all", "open")` narrows `str | list[str]` to the two literals
    ([#30762](https://github.com/astral-sh/ruff/pull/30762)), and `cls == Child`
    narrows `type[Base]` to `Child`'s class object
    ([#30393](https://github.com/astral-sh/ruff/pull/30393)).
- `-0.5` is a `float`, not the `int | float` that `float.__neg__`'s annotation
    promotes to ([#30720](https://github.com/astral-sh/ruff/pull/30720)).

### What ty-types has to change

- Rust 1.98. ruff's crates declare `rust-version = "1.98"`, and ty-types pins
    1.97 in `rust-toolchain.toml` and `Cargo.toml`.
- A declaration's type is an `Option<Type>` (`DeclaredType`), since a bare
    `Final` or `ClassVar` declares none
    ([#30293](https://github.com/astral-sh/ruff/pull/30293)).
    `Collector::reference_types_of` maps `inferred_declaration(..).declared()`
    through `inner_type()` and gets an `Option<Option<Type>>`. `and_then` in place
    of `map` compiles.

With those two changes, ty-types builds against this sync and its 63 tests pass.
