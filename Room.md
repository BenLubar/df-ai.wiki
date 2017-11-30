***This page is currently under construction. For now, I have written the type of each field in the JSON as a Go-like type declaration, but this documentation will become more human-readable over time.***

- type: `enum`
- corridor\_type: `enum`
- farm\_type: `enum`
- stockpile\_type: `enum`
- nobleroom\_type: `enum`
- outpost\_type: `enum`
- location\_type: `enum`
- cistern\_type: `enum`
- workshop\_type: `enum`
- furnace\_type: `enum`
- raw\_type: `VariableString`
- comment: `VariableString`
- min: `[3]int`
- max: `[3]int`
- exits: `[]Exit`
- accesspath: `[]RoomID`
- layout: `[]FurnitureID`
- level: `int`
- noblesuite: `NobleSuiteID`
- queue: `int`
- workshop: `RoomID`
- stock\_disable: `[]enum`
- stock\_specific1: `bool`
- stock\_specific2: `bool`
- has\_users: `int`
- temporary: `bool`
- outdoor: `bool`
- single\_biome: `bool`
- require\_walls: `bool`
- require\_floor: `bool`
- require\_grass: `int`
- in\_corridor: `bool`

## Exit

- 0(tag): `RoomTag`
- 1(x): `int`
- 2(y): `int`
- 3(z): `int`
- 4(context): `optional<map[VariableName]VariableString>`

## Furniture

- type: `enum`
- construction: `enum`
- dig: `enum`
- x: `int`
- y: `int`
- z: `int`
- target: `FurnitureID`
- has\_users: `int`
- ignore: `bool`
- makeroom: `bool`
- internal: `bool`
- comment: `VariableString`
