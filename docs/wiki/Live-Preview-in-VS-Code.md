Lamda RED Preview runs `lmdred` when you save a Drizzle file in desktop VS Code
and shows the resulting diagram alongside the source.

## Preview and export

1. [Install the compiler](https://github.com/Asncodes-80/lamda_red/wiki/Install-lmdred) and check that `lmdred --version` works.
2. Follow the [Lamda RED Preview setup guide](https://github.com/Asncodes-80/lamda_red/blob/main/vscode-preview/README.md) to set up the companion extension and the Drizzle syntax highlighting extension.
3. Save a `.zz` file to render the diagram. Select **Export diagram** in the preview to export the current editor contents before saving.

The extension saves editable mxGraph XML and three PNG sizes in `lmdred-out/`
beside the source file. See the [CLI export guide](https://github.com/Asncodes-80/lamda_red/wiki/Export-PNG-and-draw.io-XML)
for output formats and file naming when running the compiler directly.
