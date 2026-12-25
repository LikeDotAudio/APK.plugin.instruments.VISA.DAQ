# Architecture — INSTRUMENT.DAQ

← [Manual and Artifacts](INDEX.md)

4 models, 0 command tables, ports 16000 to 16003.

```
INSTRUMENT.DAQ/
  thing.json          roles on the bench (authored)
  gui/                DAQ.json
  <Model>/            <Model>.gui and <Model>.api.json
  Documentation/      wiki; SDK.md and SDK/ are generated
```

Models: 34970A, 34972A, 34980A, DAQ970A.

## Flow

1. DATABASE.server.BIM holds one part for each model. Its panel generator writes the files here.
2. `_komand/generate_device_apis.py` writes each `api.json` from `_komand/baselines/DAQ.json`.
3. The images of NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the library.
4. The orchestrator stamps one panel for each discovered box and publishes it retained.
5. A press reaches KOMAND on the bus. KOMAND writes SCPI to the write topic of the box. The VISA plugin does the exchange.
6. KOMAND publishes the reply retained under `Reading/<command>`.

## SDK pages

`_komand/family_sdk_docs.py` writes `README.md`, `SDK.md` and one page for each model. The box connectors on each page come from the BIM part.
