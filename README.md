# RolandTools
Apps for managing Roland’s universe of rack-mount and desktop (Boutique) synthesizers, using MIDI and USB interfaces. The development environment is FPC/Lazarus, chosen for its open-source nature. The goal is to cover the full range of editing capabilities for each device, including support for backups and comprehensive patch management.

## Device descriptors · draft 0.1

This repository currently contains documentation and research for three Roland instruments. The design is under review. Hardware validation is pending.

- [Descriptor format and design decisions (Spanish)](docs/descriptors/format.md)
- [Parameters, data types and bindings (Spanish)](docs/descriptors/parameters.md)
- [Filter cutoff across three instruments (Spanish)](docs/descriptors/cutoff.md)
- [Comparable JSON descriptor drafts (cutoff)](docs/descriptors/examples.md)
- [Expanded parameter catalogs and review status (Spanish)](docs/descriptors/catalogos.md)
- [TVF presentation design for the three models (Spanish)](docs/descriptors/presentation-tvf.md)
- [Container, views, sessions and MIDI transport (Spanish)](docs/descriptors/contenedor-vistas-sesiones-transporte.md)
- [Shared MIDI ports, queues and device identity (Spanish)](docs/descriptors/puertos-colas-identidad-midi.md)
- [SysEx transactions and recovery for D-110 and JV-2080 (Spanish)](docs/descriptors/transacciones-sysex-d110-jv2080.md)
- [SysEx test plan and synthetic traces (Spanish)](docs/descriptors/pruebas-trazas-sysex.md)
- [MIDI test environment and execution template (Spanish)](docs/descriptors/entorno-laboratorio-midi.md)
- [MIDI trace and simulator scenario formats (Spanish)](docs/descriptors/formato-trazas-escenarios-midi.md)
- [Lazarus bindable controls and designed surfaces (Spanish)](docs/descriptors/componentes-vinculables-lazarus.md)
- [Runtime resolution of visual bindings (Spanish)](docs/descriptors/resolucion-vinculos-ejecucion.md)
- [View subscriptions and session state synchronization (Spanish)](docs/descriptors/suscripciones-sincronizacion-sesiones.md)
- [Concurrent edits and conflict resolution (Spanish)](docs/descriptors/ediciones-concurrentes-conflictos.md)
- [First simulated TVF prototype scope and phases (Spanish)](docs/descriptors/primer-prototipo-tvf-simulado.md)
- [Cross-model examples and acceptance cases (Spanish)](docs/descriptors/comparison.md)

| Model | Device profile | MIDI reference with original appendices |
|---|---|---|
| D-110 | [Tone, Timbre and Partial](models/roland/d-110/README.md) | [Word](models/roland/d-110/Roland_D-110_MIDI_Implementation.docx) |
| JV-2080 | [Patch, Performance and Rhythm](models/roland/jv-2080/README.md) | [Word](models/roland/jv-2080/Roland_JV-2080_MIDI_Implementation.docx) |
| JD-08 | [Parts, tones and SVD](models/roland/jd-08/README.md) | [Word](models/roland/jd-08/Roland_JD-08_MIDI_Implementation.docx) |

### JD-08 research

- [JDTools review](docs/research/JDTools_Revision_JD08.md) and [SVD record map](models/roland/jd-08/JD08_Mapa_SVD.csv)
- [JD08PatchManager review](docs/research/JD08PatchManager_Revision.md) and [schema differences](models/roland/jd-08/JD08_Diferencias_Esquemas.csv)

The two reviews are historical research notes, including earlier experiment snippets. The field maps share a source. The CC mappings in the SVD map are hypotheses. No device backups or application sources are included. Keep individual backups, MIDI captures and local port settings out of version control.

The appendices reproduce sections of the Roland manuals credited in each reference. The research notes identify their upstream projects and licensing terms. This is an independent project.
