Use the `lmdred` CLI to export an image for documents and an editable mxGraph
XML file for draw.io (diagrams.net).

```sh
lmdred sample.zz my-diagram
```

The command writes `my-diagram.png` and `my-diagram.xml`. Open the XML in
draw.io to edit its shapes, connections, and routing waypoints.

## Export a high-resolution PNG

If `lmdred --help` lists `--export-set`, run the following command.

```sh
lmdred --export-set sample.zz my-diagram
```

| File                      | Output                   |
| ------------------------- | ------------------------ |
| `my-diagram.xml`          | Editable draw.io diagram |
| `my-diagram-compact.png`  | PNG rendered at 1×       |
| `my-diagram-document.png` | PNG rendered at 2×       |
| `my-diagram-high.png`     | PNG rendered at 4×       |

For very large diagrams, the compiler reduces all three PNG scales
proportionally to fit canvas limits.

## Choose where files are written

Input and output paths are relative to the terminal's current working directory.
The output directory must already exist. Supply an output stem and the compiler
appends the extensions.

```sh
lmdred "my diagrams/train.zz" "reports/train"
lmdred -- "-file.zz" result
```

With no input argument, the compiler reads `sample.zz`. With no output stem, it
uses `output`. Successful writes replace existing output files at the selected
paths. A filesystem error can leave part of the output set written.

See the [full CLI reference](https://github.com/Asncodes-80/lamda_red#cli-usage) or [export from VS Code](https://github.com/Asncodes-80/lamda_red/wiki/Live-Preview-in-VS-Code).
