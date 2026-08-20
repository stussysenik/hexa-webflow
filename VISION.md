# The Vision — one document, one bet

**The product:** a visual medium where an app is a pure function of an immutable
document (the IR). Prompt it into existence, edit it by touching the running render,
bind it to real content and commerce, and ship it everywhere the document compiles —
web, macOS, iOS, Android, Linux. One GUI from design → prototype → product → maintained
business, for greenfield and brownfield alike.

**The one-sentence claim (the partner-repeatable version):**
> Unlike Figma/Webflow/V0/Cursor, our apps *are* their documents — so generation,
> visual editing, versioning, CMS binding, and native compilation are all the same
> operation on the same immutable data, not five tools stitched with exports.

## Why this is already real

The kernel exists and is verified milestone-by-milestone: `~/Desktop/ir-experiment`
(Nim, M1–M9 green, M10 in flight). Prompt → Cerebras (~1s) → validated IR → running
app; a second prompt morphs it with user state intact; every version lives in an
immutable edit graph with time travel and branching; the same document compiles to
real Swift App Intents, survives cross-process writes through a lock-verified disk
store, and is indexed by macOS itself. Nobody else demoing "AI app builders" can show
an OS invoking their generated app with the app not even running.

## The convictions (resolved, not open questions)

1. **Immutable, data-oriented first.** State is data on disk; UI is a projection;
   every edit — human gesture, LLM morph, CMS publish — is a new version in one graph.
2. **Visual-first ≠ code-optional.** OnLook-style direct manipulation of the live
   render from day one of the editor; the IR stays readable/diffable so developers
   never hit a ceiling.
3. **Developer-first spreads it, business-first pays for it.** The kernel + IR schema
   are open source (the Linux/"power to developers" bet). The hosted editor, CMS,
   Stripe/Shopify blocks, and publishing are the paid product (the WordPress/
   Automattic model).
4. **Native emission, not interpretation, is the platform-policy shield.** We compile
   to genuine Swift/Compose surfaces. Flash died by policy; we are policy-proof by
   construction.
5. **Agent-first construction is the method and the proof.** Every feature enters as
   an OpenSpec change with a gate script; agents burn the ledger down; the company
   demonstrates its own thesis.
6. **The more structured the medium, the smarter the AI.** Generative UI over code
   soup is the classical era; a typed immutable IR is the paradigm after it — models
   emit and edit structure they can verify. AI pipelines themselves are built here
   the same way: a node-based graph of model calls, tools, and data bindings is just
   another document in the same edit graph, not a separate product.
7. **No-BS revenue, bootstrap-first.** The hosted product charges from its first
   public day (publishing, CMS, commerce blocks). Revenue is a design constraint,
   not a phase. We rely on no one: the build is financed by discipline (~$1k/mo
   burn), funding is optional leverage to be taken only on our terms, on evidence,
   never on need. Today (2026-07-19) is the single planning day; the next 720 days
   are building.

## The stack (decided; revisit only on proven pain)

- **Kernel / renderer / compilers: Nim** — already compiles one core to JS and native
  C. It *is* the "runs everywhere" backbone; no rewrite.
- **Hosted platform (collab, presence, CMS, billing): Elixir/Phoenix** — added in
  Phase 2 when multiplayer/hosting begins; the right tool for realtime sync, and it
  never touches the kernel boundary (it speaks IR over the wire).
- **Hexa, OCaml, Scala: no.** No load-bearing role today. "Hexa" survives as brand if
  desired. Any new language must displace a *measured* failure of the above.

## Adoption thesis — why they come, in order

| Phase | Who arrives | Why they can't get it elsewhere |
|---|---|---|
| 1. Demo/OSS kernel | developers, tinkerers | prompt→app→morph→time-travel→Siri, locally, open source |
| 2. Hosted editor | designer-founders | visually edit the AI's output *without* code soup; ship with CMS+Stripe in one place |
| 3. Parity + brownfield | teams, businesses | same document runs web+native; existing code lifts into the IR |

The wedge persona for the first paid product: **the designer-founder shipping their
first real product** — today forced through Figma → React → deploy → Stripe as four
cliffs. We make it one canvas.

## What is not claimed

Brownfield import, Android/Compose emission, and hardware are roadmap (see
ROADMAP-720.md), not promises. We ship gates, not adjectives — every milestone keeps
the ir-experiment discipline: a verify script whose green exit is the only definition
of done, and an honest "what is not claimed" section.
