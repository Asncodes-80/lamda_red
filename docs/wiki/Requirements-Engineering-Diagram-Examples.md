Use these rendered Drizzle examples to choose notation for requirements
refinement, risk analysis, goal conflicts, and interactions between agents and
system objects.

## Requirements refinement

Each connection can carry an independent marker and arrowhead. The thicker
outlines mark the leaf requirements.

![Requirements refinement tree with three thick-outlined leaves](https://raw.githubusercontent.com/Asncodes-80/lamda_red/main/docs/images/requirements.png)

[Requirements refinement source](https://github.com/Asncodes-80/lamda_red/blob/main/sample/requirements.zz)

## Rail goal conflicts

Shared branches group related refinements. Zigzags connect conflicting goals
across the tree.

![Rail requirements goal diagram with shared junctions and zigzag conflicts](https://raw.githubusercontent.com/Asncodes-80/lamda_red/main/docs/images/rail-conflicts.png)

[Rail goal conflict source](https://github.com/Asncodes-80/lamda_red/blob/main/sample/rail-conflicts.zz)

## Authentication risk

Mirrored shapes show problems that prevent sign-in. An outer zigzag shows a
conflict introduced by a recovery option.

![Authentication risk diagram with a conflict routed around the right side](https://raw.githubusercontent.com/Asncodes-80/lamda_red/main/docs/images/auth-risk.png)

[Authentication risk source](https://github.com/Asncodes-80/lamda_red/blob/main/sample/auth-risk.zz)

## Compile an example locally

From the repository root, run the following command to write `requirements.png`
and `requirements.xml`.

```sh
lmdred sample/requirements.zz requirements
```

For more examples, see the [README reference gallery](https://github.com/Asncodes-80/lamda_red#reference-diagrams).
