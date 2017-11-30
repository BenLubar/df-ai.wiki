***This page is currently under construction. For now, I have written the type of each field in the JSON as a Go-like type declaration, but this documentation will become more human-readable over time.***

- action: `enum`
- continue: `optional<bool>`
- match: `Filter<Room>`
- count: `Count<Room>`

# Between

- `int`

or

- 0(min): `int|null`
- 1(max): `int|null`

# Filter&lt;T&gt;

- *name*: `optional<T|[]T>`
- *name*\_not: `optional<T|[]T>`

# Count&lt;T&gt;

- *name*: `optional<Count|[]Count>`

## Count

- match: `T|[]T`
- is: `Between`

# Enum

- *name*: `optional<enum|[]enum>`
- *name*\_not: `optional<enum|[]enum>`

# EnumSet

- *name*: `optional<enum|[]enum>`
- *name*\_not: `optional<enum|[]enum>`

# String

- *name*: `optional<string|[]string>`
- *name*\_not: `optional<string|[]string>`

# Room

- status: `Enum`
- type: `Enum`
- corridor\_type: `Enum`
- farm\_type: `Enum`
- stockpile\_type: `Enum`
- nobleroom\_type: `Enum`
- outpost\_type: `Enum`
- location\_type: `Enum`
- cistern\_type: `Enum`
- workshop\_type: `Enum`
- furnace\_type: `Enum`
- raw\_type: `String`
- comment: `String`
- accesspath: `Count<Room>`
- layout: `Count<Furniture>`
- has\_owner: `optional<bool>`
- has\_squad: `optional<bool>`
- level: `Between`
- workshop: `Filter<Room>`
- users: `Between`
- stock\_disable: `EnumSet`
- stock\_specific1: `optional<bool>`
- stock\_specific2: `optional<bool>`
- has\_users: `Between`
- furnished: `optional<bool>`
- queue\_dig: `optional<bool>`
- temporary: `optional<bool>`
- outdoor: `optional<bool>`
- channeled: `optional<bool>`

# Furniture

- type: `Enum`
- construction: `Enum`
- dig: `Enum`
- target: `Filter<Furniture>`
- users: `Between`
- has\_users: `Between`
- ignore: `optional<bool>`
- makeroom: `optional<bool>`
- internal: `optional<bool>`
- comment: `String`
