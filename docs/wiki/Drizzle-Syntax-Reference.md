Drizzle describes requirements engineering diagrams in UTF-8 text. Declare
goals, risks, agents, and objects, then connect them by ID.

```drizzle
layout up
Goal @1,0 = /Safe departure/
Software @0,1 = !/Verify the lock signal/
Assumption @2,1 = !/The door sensor works/

Software, Assumption __> Goal [o]
```

The two leaf nodes share a branch with an open circle and a single arrow into
the goal.

## Shapes and labels

| Declaration                        | Shape                 |
| ---------------------------------- | --------------------- |
| `G = /Safe journey/`               | Goal                  |
| `R = \Signal lost\`                | Risk                  |
| `A = <Train controller>`           | Agent                 |
| `D = ~Doors are locked in motion~` | Descriptive statement |
| `O = [Train]`                      | Object                |
| `Send = (Send command)`            | Action                |
| `N = {Controller responsibility}`  | Note                  |
| `C = {{Reason for the obstacle}}`  | Cloud annotation      |
| `Check = ^Speed confirmed?^`       | Diamond               |

Start IDs with an ASCII letter. IDs are case-sensitive and can contain letters,
digits, and single underscores between alphanumeric characters. Prefix a shape
with `!` for a thicker outline, use `&&` at the start of a line for comments,
and write `\n` inside a label for a line break.

## Connections and routing

- Use `__` for solid lines and `--` for dashed lines. Add `<` or `>` at either
  end for arrowheads.
- Add a label after the connection and its options, as in `A __> B : Measured
  speed`.
- Use `[o]` or `[*]` for a circle, `[zigzag]` for a conflict, or `[bar]` for an
  obstacle. A connection can use one of these markers and combine it with `[ortho]`.
- Use `layout right`, `layout left`, `layout up`, or `layout down` to set the
  flow. Use `@column,row` for zero-based placement and `via right`, `via left`,
  `via top`, or `via bottom` for outer detours.

See the [full Drizzle syntax reference](https://github.com/Asncodes-80/lamda_red#drizzle-syntax) and [rendered examples](https://github.com/Asncodes-80/lamda_red/wiki/Requirements-Engineering-Diagram-Examples).
