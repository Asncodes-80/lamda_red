## Requirements engineering diagrams from plain text

Lamda RED compiles Drizzle (`.zz`) files into PNG diagrams and editable draw.io
(diagrams.net) XML. Use it to model system goals, risks, requirements
refinements, and interactions between agents and objects. Keep the source
alongside your requirements in Git so your team can review changes and
regenerate diagrams.

![Requirements diagram showing an agent monitoring one object and controlling another](https://raw.githubusercontent.com/Asncodes-80/lamda_red/main/docs/images/object-agent.png)

## Create your first diagram

[Install the lmdred compiler](https://github.com/Asncodes-80/lamda_red/wiki/Install-lmdred), then save the following as `object-agent.zz`.

```drizzle
Input = [Object (obj1)]
Monitor = <Agent (Ag)>
Output = [Object (obj2)]

Input __> Monitor : Obj1.attribute1\nValue monitoring
Monitor __> Output : Obj2.attribute2\nState variable\nControl
```

Run this command from the directory containing the file.

```sh
lmdred object-agent.zz object-agent
```

Use `object-agent.png` in a document or open `object-agent.xml` in draw.io to
edit the diagram.

## Find a guide

- [Install lmdred on Windows, macOS, or Linux](https://github.com/Asncodes-80/lamda_red/wiki/Install-lmdred)
- [Export PNG and editable draw.io XML](https://github.com/Asncodes-80/lamda_red/wiki/Export-PNG-and-draw.io-XML)
- [Write Drizzle diagrams](https://github.com/Asncodes-80/lamda_red/wiki/Drizzle-Syntax-Reference)
- [Preview Drizzle diagrams in VS Code](https://github.com/Asncodes-80/lamda_red/wiki/Live-Preview-in-VS-Code)
- [Explore requirements engineering diagram examples](https://github.com/Asncodes-80/lamda_red/wiki/Requirements-Engineering-Diagram-Examples)

[Project README and translations](https://github.com/Asncodes-80/lamda_red#readme) · [Contributing](https://github.com/Asncodes-80/lamda_red/blob/main/CONTRIBUTING.md) · [Changelog](https://github.com/Asncodes-80/lamda_red/blob/main/CHANGELOG.md)
