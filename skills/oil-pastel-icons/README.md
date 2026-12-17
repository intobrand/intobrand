# Oil Pastel Icons | Complete Source

Version 1.1.0. This contains the 100 paired SVG designs (200 production files)
and the complete Style Skill with eight paired anchor examples. Showcase banners
and editable layouts are not included. For ready-to-use SVGs use `assets/icons/`
on light surfaces and `assets/dark/` on dark surfaces. The manifest maps each pair.

To extend the set, point your design agent to `SKILL.md` in the extracted
package, or use its documented local skills directory. Python 3 is required
for the included standard-library-only compiler and auditor.

## Quick test

Run these commands from the extracted package root.

```sh
python3 scripts/pastel_compiler.py examples/compass-explore.json --out-light out/light --out-dark out/dark
python3 scripts/icon_audit.py out/light --mode expressive --safe-inset 4 --strict
python3 scripts/icon_audit.py out/dark --mode expressive --safe-inset 4 --strict
```

## License

See [LICENSE.txt](LICENSE.txt) for commercial-use and redistribution terms.
