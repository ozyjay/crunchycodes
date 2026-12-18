# Crunchy Codes website

Static GitHub Pages website for `crunchycodes.net`, a personal maker site for
Crunchy Codes projects, notes, experiments, and developer tools.

## Site structure

- `index.html` is the homepage, with sections for recent public projects, local
  tools, project support, and contact.
- `support.html` explains how to report bugs, request features, and share
  security concerns for Crunchy Codes projects.
- `privacy.html` describes the default privacy posture for Crunchy Codes
  projects and includes project-specific notes for hosted or account-connected
  tools.
- `memoryium/` hosts Matching Pairs and Glance, the two Memoryium browser games.
  The homepage links to both activities. See `memoryium/README.md` for source
  and update instructions.
- `styles.css` contains the main site's visual treatment. There is no build step,
  JavaScript bundle, or framework.
- `404.html`, `robots.txt`, `sitemap.xml`, and `CNAME` support GitHub Pages and
  the custom domain.

## Featured portfolio

The homepage currently features recent public Crunchy Codes repositories and
model artefacts:

- **Memoryium**, relaxed matching and visual attention games hosted at
  `/memoryium/` and `/memoryium/glance.html`, with untimed answers and no account.
- **Noteboard**, a local-first Electron research prototype for branching inquiry,
  Board-level response profiles, editable Markdown synthesis with source links,
  SQLite Board storage, local Ollama, and optional ChatGPT plan usage with
  provenance-aware web research and bounded document inputs. Conversation follows
  a selected ancestral path and optional EffortReview uses local rules or an
  explicitly selected Ollama or ChatGPT assessor to recommend a model-advertised
  reasoning level while preserving the user's decision. macOS credentials use
  Touch ID or password-protected Keychain storage; local diagnostics exclude
  conversation, attachment and account content.
- **Conatus**, an independent VS Code preview that keeps conversational Guide and
  task-focused Codex Work side by side with reviewed context handovers. Effort
  Check uses local rules by default with optional Apple Foundation Models, Ollama,
  or ChatGPT assessors. Supervised automation maintains evidence-bearing milestone
  plans and can run successive verified steps or create local commits restricted
  to verified Work patches; it never pushes.
- **ModelDeck**, a local runtime manager and stable capability gateway with
  versioned Routing Profiles, manifest-approved Qwen3.5 GGUF/Vulkan candidates,
  reviewed Qwen3.8 runtime paths, tool-calling Qwen3.5 and Gemma 4 routes, Live
  worker controls, loopback OpenCode configuration, guarded state transfer, and
  read-only demo preflight, plus an offline, hash-checked SceneChat corpus review
  editor that saves approvals as local JSON.
- **Codex Router**, a local VS Code companion that recommends a current Codex
  model and reasoning effort through a deterministic policy or opt-in ModelDeck
  classifier before explicitly approved Codex App Server turns, with bounded
  sequential planning and optional output-adaptive replanning.
- **WayFinder**, a local-first VS Code research POC for explainable, SLM-native
  routing, bounded agent loops, bounded read-only workspace evidence, and live
  evidence-coverage evaluation, with privacy-safe live traces and bounded
  recovery from eligible tool errors.
- **ModelConverter**, a hardware-aware Linux workbench for planning and running
  pinned llama.cpp/Vulkan GGUF transformations while retaining provenance,
  hardware fingerprints, and validation evidence.
- **VisionModelQuest**, a local-first vision-language model explorer and
  benchmark laboratory for Framework Desktop.
- **AgentWorldLab**, an offline-first Qwen-AgentWorld evaluation harness that
  treats generated observations as untrusted data and never executes them.
- **SceneChat**, a local camera, object-detection, and multimodal
  scene-description experience with explicit privacy and replay controls,
  stable ModelDeck route checks, and request-correlated timing evidence.
- **SpeakText**, private local speech-to-text dictation for Fedora GNOME
  Wayland, with revisable IBus previews, configurable gesture controls, and a
  safe sole-physical-microphone fallback when no default source is configured;
  ordinary editor keys are held while dictation is active.
- **SpeakAs**, a local-first macOS menu-bar MVP that uses Apple's on-device
  Speech and Foundation Models to revise spoken or typed phrases into bullet,
  prose, outline, action-item, or custom documents. It preserves untouched
  material, supports local undo and clipboard copy, and fails closed when
  experimental plain-text insertion detects changed focus or content. Sessions
  are memory-only by default; an explicitly enabled development build can log
  recognised speech segments locally. There is no cloud service, analytics,
  installer, notarised release, or update mechanism, and interactive acceptance
  checks remain pending.
- **Grab**, a GNOME Wayland screenshot and GIF capture tool with clipboard,
  editing, and optional local-save workflows.
- **FollowScript**, a native iPhone speech-following teleprompter with bounded
  local alignment, editable and imported scripts, and locally stored audio and
  video takes grouped in a presentation library.
- **CameraShotPicker**, a local-first macOS SwiftUI app for browsing camera RAW
  files, ranking likely sharp images, refining a selection, and copying chosen
  originals to an export folder.
- **FocusForge**, a native Apple silicon focus-stacking prototype with alignment
  checks, inspectable source and ambiguity maps, saveable projects, and profiled
  TIFF or PNG export through a deterministic offline CPU pipeline.
- **SafeSet**, an offline macOS desktop and command-line tool for protecting and
  restoring Excel and DOCX working copies locally, with field-level editing
  permissions, approval-gated editable and result-workbook restoration, bounded
  spreadsheet regions, separately approved static analysis worksheets that retain
  pseudonymous IDs, explicit local review and redaction for long-form spreadsheet
  responses, bounded coding of additional identifiers, explicit figure and paragraph
  review, encrypted private bundles, value-free desktop diagnostics, and a documented
  Windows preview.
- **Overdraw**, a Windows-first C# proof of concept for drawing with a pen over
  a click-through full-screen layer while mouse and keyboard interaction reaches
  the underlying apps.
- **SpeechShift**, a replay-first speech-transformation demonstration with an
  opt-in, memory-only microphone path and local DSP baseline.
- **DiffusionGemma Q4 for ModelDeck**, a published self-contained GPTQ Q4 g32
  and BF16 hybrid for local text diffusion on AMD ROCm.
- **Text Diffusion Lab**, a staged text-refinement demo with scripted fallback
  and an optional ModelDeck-backed DiffusionGemma mode using native capability
  discovery and an explicit submit, poll, and cancel job lifecycle.
- **Can You Spot the Scam?**, a local-first cybersecurity awareness game.
- **Red Dust Rover**, an interactive classroom simulator that compares animated
  breadth-first search and A* across a randomly generated Mars terrain.
- **Humans in the Loop**, a crowd-controlled demonstration of AI oversight.
- **TokenTrail**, a token-level generation and probability teaching demo with
  a public hosted next-token trace page, plus the separate local project
  with ModelDeck capability discovery and cancellation controls.
- **Repartee**, a local interactive voice-conversation research MVP.
- **Bouncer**, an Android live wallpaper maker project with configurable physics,
  two-stage calibration, frame-timing telemetry, and adaptive performance controls.
- **AbletonOps**, an Ableton Move and Live knowledge and development workspace
  with source-checked groove and Axiom Pro 49 HyperControl guides, Articulation
  Stepper, and released Windows tools. LiveControl 0.5.0 provides verified MIDI,
  Arrangement, envelope, warp-marker, nested rack, chain, and drum-pad workflows
  for open Live 12.4.16 Sets. LiveOps 0.3.0 inventories libraries and saved Sets
  and provides guarded Project, Set, sample, preset, and Main WAV operations with
  durable recovery evidence. A replay-only harness scores small-model agent
  competency without operating Live.
- **Codex Local Meter**, a local-first VS Code extension that preserves reported
  rate-limit identities, shows a rolling local token pace, and keeps session
  content on the user's machine; optional live account reads use Codex App
  Server without starting a model turn.
- **Codex Local Meter App**, a native macOS menu bar companion that separates
  reported rate limits from fixed-window local activity estimates and keeps
  live account reads optional.
- **System Usage Monitor**, a GNOME extension for Framework Desktop on Fedora
  44 and 45, targeting GNOME Shell 50 and 51, with local sensor history plus
  optional Auto-Powersaver modes and diagnostics.
- **HuggingFacePull**, a local desktop, web, and CLI model snapshot manager with
  grouped model families, cache-aware removal, and optional Xet transfers.

When releasing a new project version, check:

- Any version badges, project lanes, timeline entries, and status labels in
  `index.html`.
- The Marketplace, GitHub, and issue tracker links in `index.html`.
- The support details in `support.html`.
- The privacy summary in `privacy.html` when privacy claims change.

## Publish with GitHub Pages

1. Commit these files to the repository root.
2. In GitHub, open **Settings > Pages**.
3. Set the source to the default branch and root folder.
4. Confirm the custom domain is `crunchycodes.net`.
5. Enable **Enforce HTTPS** once GitHub makes the certificate available.

GitHub Pages can publish from a private repository when the account has GitHub
Pro, Team, Enterprise, or an equivalent active education benefit. On GitHub
Free, the repository normally needs to be public for Pages.

## Local checks

This site is plain HTML and CSS, so a normal browser can open the files
directly. Before publishing, check:

```sh
git diff --check
node --test tests/*.test.mjs
```

Then open `index.html`, `support.html`, `privacy.html`, and `404.html` locally
to confirm layout and links.

## Before launch

- Add new public projects as more work is published.
- Keep documentation, demo, release, and marketplace links current.
- Add your preferred contact details to `support.html` and `privacy.html`.
- Keep `CNAME` in the repository root so GitHub Pages retains the custom domain.
