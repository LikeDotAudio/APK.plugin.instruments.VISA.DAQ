# Development ideas — INSTRUMENT.DAQ

← [Notes and Ideas](INDEX.md)

These are directions that the code and its history show. They are not a plan. Roadmap items live only in the APK.audio `roadmap.htm`.

## Cards are the missing level

A DAQ mainframe exposes what its cards expose. The Router family already describes cards in `gui/Cards.json`; a DAQ panel could use the same shape.

## One baseline, four boxes

The four models share `_komand/baselines/DAQ.json`, so a channel command changes in one place.
