***This page is currently under construction. For now, I have written the type of each field in the JSON as a Go-like type declaration, but this documentation will become more human-readable over time.***

# Plan

- max\_retries: `int`
- max\_failures: `int`
- padding\_x: `[2]int`
- padding\_y: `[2]int`

## Outdoor

- start: `RoomTag`
- outdoor: `[]RoomTag`

## Limits

- limits: `map[RoomName][2]int`
- instance\_limits: `map[RoomName]map[RoomInstanceName][2]int`

## Placeholders

- tags: `map[Tag][]RoomName`
- variables: `map[VariableName]string`

## Priorities

- priorities: `[]Priority`

# Room

- f: `optional<[]Furniture>`
- r: `optional<[]Room>`

## Instance

- p: `optional<[]Placeholder>`
- forbids placeholder field

## Template

- allows placeholder field
