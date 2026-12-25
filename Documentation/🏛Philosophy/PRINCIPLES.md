# Principles — INSTRUMENT.DAQ

← [Philosophy](INDEX.md)

1. **One thing, one repository.** The models, the panel and the SDK of this family travel together. The parent keeps only the folder name (`families.json`) and the tab (`manifest.json`).
2. **Generate from one source.** The panel and the command set of a model come from its BIM part (ROAD-3565). `<Model>.api.json` and the SDK pages are generated from the files here and are not edited by hand (`_komand/generate_device_apis.py`, `_komand/family_sdk_docs.py`).
3. **No model is named in code.** A model is a folder that holds its own `.gui` (`_komand/family_sdk_docs.py:66`). The role of the family is data in `thing.json`.
4. **No false controls.** A model with no `.komand` table gets a read-only panel. The note in `gui/DAQ.json` states this rule.
5. **Derived addresses.** A port comes from the tab and the model order, so an inserted model moves later ports. `ports.json` shows the move as a diff.
