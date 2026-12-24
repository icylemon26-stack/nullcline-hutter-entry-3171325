# Nullcline hutter-weights-1 — candidate 3,171,325 bytes

GPL-3.0-only. This source is derived from [entry 9](https://github.com/yumimi168-create/nullcline-hutter-entry/tree/ad1ef4838933c7db408915ec0bd8957baf31428b/weights-l1c), a derivative of [nullcline-hutter](https://github.com/taiwancapex/nullcline-hutter). See LICENSE and upstream source notices. The original entry 9 WASM is included as `entry-9-base.wasm` for exact reproduction. The unchanged arithmetic-coded blob was obtained from entry 9's public bundle; it is not necessary to publish that blob in this GitHub source repository.

The only change to decoding is a second pass of the existing rewriter plus outlining repeated i32 increment and shift-left-by-two instruction pairs into two tiny helper functions. It preserves i32 modular arithmetic and uses the existing statistical model and blob unchanged. `weights-l1c/outline.mjs` is the source of the final rewriter. This was generated with AI coding assistance.

Reproduce the 13,221-byte decoder (Node.js 24 recommended):

```sh
node weights-l1c/outline.mjs entry-9-base.wasm decoder-reproduced.wasm
```

Compare SHA-256 with `032d17995a74085f7ac8430b978490350ac7bec8ff6aff56303aaac93123bf38`.

The unchanged 3,158,104-byte blob has SHA-256 `62483b1bcb741866600f8ea7d5e90c9d0e1733e7537ce50d1c09447be0bcc9c7`. It is the remainder of the public entry 9 bundle after its first 13,377 decoder bytes: https://nullcline.taiwancapex.com/api/hutter/bundle?entry=9 .

Run the original verifier from https://github.com/taiwancapex/nullcline (commit 81500bfd8196bd43304a15509193a9ed613153eb), from that checkout:

```sh
node causes/hutter/verify.mjs --task causes/hutter/tasks/hutter-weights-1.json --decoder /path/to/decoder.wasm --blob /path/to/blob.bin
```

Local verifier verdict `improves`, 3,171,325 bytes total; 156 bytes smaller than entry 9's 3,171,481-byte total at the time of measurement (2026-12-24). See `verify.json`. This document states local verification only and does not claim server acceptance or a current record.
