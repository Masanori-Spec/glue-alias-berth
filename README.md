# GlueAliasBerth

[配布ZIPをダウンロード](./GlueAliasBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Clean up duplicate custom glue points without changing connector meaning. Diagram generators can assign multiple IDs to identical points; deleting an ID breaks attachment, while merging by current coordinate alone can change behavior after resizing. This bounded, editable Draw interchange tool retains exact alignment, offset, escape direction, protected IDs, standard ports and connector attachment.

## Use

Python 3.10+, stdlib only. Offline; no API, account or fee.

```sh
python3 glue_alias.py examples/case00.fodg examples/case00.json cleaned.fodg receipt.json
```

Both output paths must be new. Open input and output in LibreOffice Draw and inspect. Exit 0 = output; 2 = minimum exceeds budget (receipt only); 3 = unsupported or invalid. I/O failures may leave incomplete new files; original is not overwritten. Policy: `{"protected":{"A":[4,7]},"max_points":24}`. A is the rectangle xml:id, 4/7 are protected custom IDs. Protect intentionally distinct semantic roles. Protected IDs and endpoints targeting them stay in place. All unique unused points are retained. Standard IDs 0–3 are unchanged. The receipt reports every old-to-retained custom ID.

## Scope and optimality

Only single-page ODF 1.3 FODG generated in the supported subset: named untransformed rectangles, line/standard connectors explicitly attached at both ends, simple solid/none paint, one master/layout, no text or external resources. Exact 0.01 mm coordinate units mm/cm/in; explicit eight supported anchor alignments and escape direction. No arbitrary ODG or FODG roundtrip, groups, transforms, arbitrary shapes, scripts or percentages. Explicit custom connector endpoint mismatch greater than 0.005 mm is rejected. Use compatible diagram-generator output (make_examples.py). Actual Draw may renumber shape/glue IDs on save; numeric-ID protection applies to our FODG output, not native save. The multipage proof decks are inspection artifacts, not CLI inputs.

Absolute anchor (u,v), offset (dx,dy), box (x,y,w,h) yields (x+u*w+dx, y+v*h+dy). Equivalence key is (anchor, exact offset, escape direction). Each class needs all protected IDs or one representative when none are protected. Select that representative with maximum endpoint usage to minimize changes; ties prefer smallest ID. If multiple locks, others map to smallest lock. Exact minimum count, then changed references, then retained IDs; not arbitrary routing optimization.

Hero: A4/A7 are protected identical ports; A9 maps to A4. A11 differs in escape; A15 (left+35mm) coincides with A4 (right+0mm) only at base width. A20/A22 merge; B4/B8/B10 merge to B4. JSON receipt is authoritative.

## Verification

- 31 synthetic diagrams, 28 output / 3 budget holds; 397→202 custom points, 197 rewired endpoints.
- Independent exhaustive subset oracle: 671 cases, 145,486 subsets, 7,654 endpoint probes; 19 malformed/policy tests rejected. Independent affine signatures sampled at three sizes rather than production keys.
- Actual LibreOfficeDev 26.8.0.0.alpha0: 84 pages per source/compact aggregate (base and two resized/moved, explicit custom fallback coordinates synchronized), 798 actual native connector paths and signatures match; 3,096 custom endpoint probes exact at 0.01mm. Source/compact direct and saved/reopened RGB comparisons cover 21,661,248 pixel positions, zero difference; direct vs saved/reopened likewise zero at 21,661,248 positions (MuPDF 72 dpi; not PDF-byte equality).
- Incorrect merge A15→A4 causes 6mm native shift at changed width. Separate spec percentage diagnostic authored at 50% saves as 0cm in tested build. Percentages unsupported. Another experiment showed stale explicit fallback coordinates can remain upon importing; hence the guard. Dimension variants are generated equivalent files, **not GUI live resize tests**. No guarantee about arbitrary ODF, other versions, live editing/routing, or market demand.
- native_artifacts contains editable source/compact ODG proof decks, FODG, PDFs, negative/percent diagnostics, SHA hashes; examples/outputs contain 31 inputs+policies, 31 receipts and 28 supported output FODGs. Result JSONs are executed proof.

## Reproduce

Optional tests require installed LibreOffice soffice and Python PyMuPDF. Core needs neither.

```sh
bash tests/verify_release.sh "$(pwd)/../glue-fresh-proof"
```

Tests regenerate synthetic fixtures, actual CLI results, exact oracle, native save/reopen/raster, and archive readback. Native ODG/PDF metadata may vary on generation; original archive hashes and regenerated native semantic/pixel evidence are checked separately. See SOURCES.md. MIT.
