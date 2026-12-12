# Reviewed upstream adaptation: Pstack 0.15.51

The draft updates the reviewed 0.15.46 snapshot by 104 files. The two new explicit workflows are adapted for the portable host. Help, recipes and Eval follow them with scoped evidence, deterministic controls and documented host access only. Statechart retains TLA+ safeguards and adds Lean proof-evidence guidance; the 88 new Lean runtime and test files remain source-only, along with all previous statechart scripts. None was executed or packaged. Manifests and upstream guide material are source-only.

Setup remains optional. A shared host contract resolves unconfigured worker model choices at use time without storing model release IDs; explicit choices and cross-vendor review safeguards remain in place.

Pinned source: [cursor/plugins](https://github.com/cursor/plugins/tree/c6a1d764ee9eb0308ee099e17c04e566c76128b9/pstack), subtree `defc4895e1ba72b7192d051a9560ee9d0c6ad363`. This is adapter review, not approval to merge or evidence that a live model selected these defaults.
