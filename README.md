# StringSlotReceipt

[配布ZIPをダウンロード](./StringSlotReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline migration receipt for fixed-length HDF5 string datasets and their shared reader memory types.**

An exported packing code has four significant bytes. Choosing a four-byte null-terminated file type may actually leave space for only three bytes plus a terminator. A SPACEPAD path can lose trailing spaces considered significant under NULLPAD. Narrowing UTF-8 by bytes can leave a partial multibyte sequence. A sufficiently wide on-disk field can still lose bytes when the downstream H5Dread memory datatype is narrower.

StringSlotReceipt models a bounded set of source byte slots and HDF5 memory→file→reader fixed-string transfers. It separates write rejection, read rejection, stored raw bytes, logical payload, and strict text decode; proposes the minimum permitted datatype-setting change preserving selected observations; and optionally writes a separate actual HDF5 file and reopens it. It never edits an existing HDF5 file, transcodes source data, widens a production dataset in place, or accepts arbitrary HDF5 input.

日本語: README.ja.md. MIT. Python 3.10+ standard library only for ordinary offline planning; no network, account, package install or real data required. Optional native C API verification is pinned to an already installed HDF5 1.14.5 serial shared library (libhdf5_serial.so.310, Linux x86-64 little-endian ABI as tested). No external native code is bundled.

## Quick start

From the extracted ZIP:

    python string_slot.py examples/01-nullterm-width/contract.json --out my-review
    python string_slot.py examples/01-nullterm-width/contract.json --native-check --out native-review
    python string_slot.py native-review/repaired-contract.json --native-check
    python check_h5.py native-review/repaired-contract.json native-review/repair.h5

The first synthetic example starts from a 4-byte NULLPAD source including ABCD. The candidate file type is 4-byte NULLTERM; conversion drops the fourth byte to leave a terminator. Selecting NULLPAD at width 4, or widening to NULLTERM width 5, can restore the logical code. Both alter one setting; the smaller file slot extent is preferred, so the plan selects width 4 NULLPAD. The actual HDF5 output is re-opened independently in the final command. Use only this tool's own generated artifact with check_h5.py.

Exit code 0 = already_matches or repairable; 2 = blocked (no feasible configuration in the supplied choices); 1 = input error, invalid baseline transfer, native disagreement or operational error. A proposal is never applied to an existing dataset. A fresh output directory is required; stdout is JSON identical to receipt.json.

## Input contract (schema 1)

See examples/01-nullterm-width/contract.json. Required fields only; duplicate/extra JSON fields rejected.

- datasets: 1..6 flat one-dimensional synthetic fixed-string datasets. Each has id, source (source memory datatype), consumers (1..2 shared reader names) and rows (1..60). Total rows <=240, at most two distinct readers. Every reader listed in profile maps must be used.
- Every datatype is {width: integer bytes 1..64, pad: nullterm/nullpad/spacepad, cset: ascii/utf8}. Source types are fixed; file and reader types may vary in the allowed menus.
- Each row has id, slot (exact lowercase hexadecimal complete raw source memory slot, width*2 hex chars), storage (list of storage observations), read (mapping from every listed consumer to its observation list). Dataset, reader and row IDs are ASCII letters/digits/underscore/hyphen 1..24 chars; row IDs unique within a dataset; dataset IDs unique.
- baseline/candidate: files maps each dataset ID to a file datatype; readers maps both shared reader names to memory types. Baseline must complete every write and listed read in the model, but its data may already be truncated, malformed or missing a terminator; those facts are reported separately.
- allowed: files/readers maps each ID to {widths,pads,csets}, nonempty unique lists. Max eight width options, three pads, two CSETs. Candidate type must be in the menu. Singleton options lock settings. Baseline need not be selectable.

Storage and reader observations are any subset of:
- slot_hex: exact full fixed-width bytes including pad bytes.
- payload_hex: bytes interpreted by the declared padding rule.
- text: strict ASCII/UTF-8 decode, represented as {valid,value}; invalid is {valid:false,value:null}, not text with replacement characters.
- null_terminated: true or false for NULLTERM, otherwise null.
- nonzero_after_first_null: whether a NULLTERM/NULLPAD raw slot includes nonzero bytes after its first NUL (a diagnostic flag, not interpreted text).

Selected observations compare to the baseline. Empty lists are permitted; unobserved payloads/bytes may differ. The proposed transfer must nevertheless complete all writes/reads, every resulting payload must decode strictly under the declared CSET, and every NULLTERM output must contain a NUL. Existing invalid baseline text cannot be declared acceptable by a repair that merely reproduces it. A source slot's logical payload must itself decode under the declared CSET, but an unterminated or noncanonical source slot may be provided to investigate identical-type bypass. Source and hidden-byte diagnostics are always included in the report.

Use only non-sensitive test strings/hex. Contract <=512 KiB. No arbitrary HDF5 input parsing, variable-length strings, compound or nested datasets, attributes, custom conversion handlers, chunking/compression, endianness conversion, locale, binary blobs in text, non-ASCII/UTF-8 encodings, or HDF5 format repair. Inputs are expected explicit source slots, not a reconstruction from already-truncated stored bytes.

## Conversion model and actual boundaries

The tested HDF5 fixed C-string datatype properties are byte width, string padding and character set. The synthetic native consumer uses H5T_C_S1 copies and H5Tset_size/H5Tset_strpad/H5Tset_cset. For the supported tested HDF5 1.14.5 routes:

- Identical source and destination type is a raw byte copy. A noncanonical slot can survive despite what its padding label suggests.
- For different types with the same CSET, NULLTERM/NULLPAD source payload ends at first NUL, or full width when absent; SPACEPAD source removes trailing ASCII space bytes only. Embedded NULs in SPACEPAD payload are not stripped by the model's payload function.
- Destination NULLTERM reserves one byte for NUL and zero-fills. NULLPAD uses up to its byte width and zero-fills. SPACEPAD uses up to its byte width and space-fills. A byte-level truncation can break Unicode code units; equal byte width does not imply equal payload across padding modes.
- Observed ASCII↔UTF8 fixed-string conversions were rejected in the installed native library, even if the bytes were ASCII. The tool does not pretend that changing datatype metadata is transcoding.
- The file write consumes source memory slots; the subsequent reader consumes the *stored file bytes*, not original source. A wider reader cannot recover earlier lost bytes.
- Text decoding here is explicit strict Python ASCII/UTF-8 interpretation of the payload. HDF5 itself is not assumed to validate or transcode UTF-8. A SPACEPAD logical payload may include U+0000; this is outside the interpretation of arbitrary downstream C APIs. Diagnostics identify hidden nonzero contents after a NULLTERM/NULLPAD NUL; unless explicitly observed, the planner does not require these hidden bytes to be retained.

This is a measured bounded model, not a statement about every HDF5 version, language binding or library build. Native verification compares all stored and read slot bytes and transfer status, not only selected logical fields.

## Exact choice and factorization

The shared reader types connect datasets. The solver enumerates the allowed tuple of reader datatypes (at most 48 choices per reader, at most two readers). For each fixed reader tuple, each dataset's file type is independent of the others; test its allowed file types against all its rows and all its selected reader observations. Reject any reader tuple if a dataset has no feasible file type.

The objective minimizes:
1. Total changed settings (width, pad, cset each count once per reader or file type compared to candidate).
2. Total fixed storage slot bytes across datasets, then total reader slot bytes across the listed dataset read routes (not HDF5 container size, runtime peak memory, or throughput).
3. Deterministic lexicographic sequence of (width,pad,cset) for sorted reader IDs then sorted dataset IDs.

With readers fixed, choosing each file's local minimum of setting count, file slot bytes and lexical type yields the full-profile minimum. This permits a 6-dataset × 2-reader case with 48 choices each (28,179,280,429,056 nominal full profiles) to be solved without Cartesian enumeration of all file-type combinations. Cache stores up to 4,096 dataset/reader projection feasibility results. The already-matching candidate is the zero-setting-change minimum. No optimum outside the supplied finite choices is claimed.

## Review and native file evidence

- receipt.json: source, baseline and candidate raw slots/payloads/text, termination/hidden-byte diagnostics, status of writes/reads, selected differences and mandatory validity failures. If feasible: selected types, changed settings, storage/reader byte extents, and entire repair trace.
- differences.tsv: dataset and JSON detail for each selected/mandatory difference.
- repaired-contract.json: only candidate profile replaced, input rows/source types/allowed menus unchanged.
- slots.tsv: exact chosen raw slot and payload hex plus strict text result per dataset row, storage stage or reader.
- repair.h5: produced only when --native-check is used with --out and a feasible plan. No blocked configuration HDF5 is delivered. The file contains the actual synthetic datasets, with datatype metadata and raw slots checked. It is generated using native H5Dwrite from source slots, closed, then reopened and read with the on-disk type and each reader type. Dataset object tracking times disabled for reproducibility in this specific HDF5 version. check_h5.py uses actual H5Fopen/H5Dopen2/H5Dread and verifies actual type metadata/extent/raw slots of the output against the repaired contract.

Actual HDF5 errors are reported without raw C-library error stacks in the deterministic receipt. Native verification is in isolated temporary files for baseline and candidate, even when a transfer is rejected. No arbitrary existing HDF5 file is modified. Use check_h5.py only for the artifact generated by this application, with its matching contract.

## Included examples

- 01/02 fixed NULLTERM width edge, feasible vs locked.
- 03 SPACEPAD removes significant trailing spaces.
- 04 UTF-8 mid-code-unit truncation.
- 05/06 file/reader CSET mismatch rejects.
- 07 identical-type bypass retains nonzero bytes after NUL, unlike converting.
- 08 unterminated source NULLTERM, proposed result must be properly terminated or use a non-NULLTERM type.
- 09 embedded NUL under SPACEPAD.
- 10 equal change count, minimize file slot bytes.
- 11 reader width can truncate an intact file slot.
- 12 logical UTF-8 only; different widths are intentionally allowed.
- 13 valid ASCII truncation unobserved, 14 invalid UTF-8 blocked even if unobserved.
- 15 shared reader conflict: individually feasible, cannot jointly select one padding for both datasets.
- 16 multiple consumer routes; 17 mixed CSET with separate readers.
- 18 all spaces under SPACEPAD; 19 width-one NULLTERM boundary; 20 hidden-byte diagnostic; 21 invalid baseline observation; 36 large factorization.

## Primary sources and portfolio difference

- HDF5 atomic datatypes, H5Tset_strpad / H5Tset_cset: https://support.hdfgroup.org/documentation/hdf5/latest/group___a_t_o_m.html
- HDF5 datatype conversion and transfer: https://support.hdfgroup.org/documentation/hdf5/latest/_h5_t__u_g.html
- H5T C API: https://support.hdfgroup.org/documentation/hdf5/latest/_h5_tpublic_8h.html
- h5py fixed-length string behavior: https://docs.h5py.org/en/stable/strings.html (fixed strings may truncate; h5py itself was not used in our tests).

HDF5 provides low-level typed transfer. This tool adds an explicit end-to-end slot/payload/text observation contract, shared-reader compatibility and exact bounded minimum type-change plan plus independent re-openable synthetic HDF5 evidence. Existing portfolio SlabPairReceipt concerns point vs hyperslab selection pairing; DimensionScaleReceipt concerns dimension scale metadata, not fixed-string conversion. StringBerth concerns spreadsheet shared strings. This is distinct from those inspected workflows, not an exhaustive market or patent novelty claim.

## Verification

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/guards.py

In a separate fresh extraction, rename examples aside and run python -B tests/fixtures.py. Native checks require the tested library. See verification/*.json and VERIFICATION.md. Outputs include actual HDF5 files, generated solely from synthetic slots. Real service data, other HDF5 builds/bindings, actual importer integrations, variable-length or arbitrary HDF5 types, production performance and customer demand are unverified.
