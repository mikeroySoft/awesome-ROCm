# Contributing to Awesome ROCm

Thanks for helping keep this list useful and accurate.

## What belongs here

To be included, a project must:

1. **Be open source** — Apache 2.0, MIT, BSD, GPL, or similar. No proprietary tools.
2. **Work with ROCm** — Either natively targets ROCm/HIP, or has documented, working ROCm/AMD GPU support. "Might work" doesn't count.
3. **Have substance** — Either meaningfully popular (stars, downloads, activity) or uniquely valuable in the AMD GPU ecosystem.
4. **Be maintained** — Abandoned projects will be removed. Last commit > 2 years ago needs a strong case.

## What doesn't belong

- Personal forks without meaningful changes
- Tutorials or blog posts (use the Community & Learning section only for high-signal resources)
- Projects with ROCm support that's broken, experimental, or undocumented
- Anything requiring proprietary AMD software (ROCm itself is the base — dependencies on unpublished internal tools don't count)

## How to submit

**Option A — GitHub Issue:**
Use the "Suggest a project" issue template. Fill it out completely. Partial submissions will be closed.

**Option B — Pull Request:**
1. Fork this repo
2. Add your entry to the appropriate section in `README.md`
3. Follow the existing format: `- [Name](URL) ⭐ approximate-stars — One sentence description. Note any ROCm-specific install step or caveat.`
4. Open a PR with a brief explanation of why it belongs

## Format

```markdown
- [Project Name](https://github.com/org/repo) ⭐ 12k — What it does in one sentence. Any ROCm-specific notes.
```

- Star count is approximate and optional but helpful for popularity context
- Keep descriptions factual, not promotional
- ROCm-specific caveats (e.g., "Linux only", "RDNA3+", "use `--device rocm` flag") are valuable — include them

## Removing entries

File an issue with:
- The entry URL
- Why it should be removed (broken, abandoned, never actually worked on ROCm, etc.)

Maintainer makes the call. When in doubt, entries stay.

## Code of conduct

Be direct and factual in reviews. Disagreements about what belongs are fine — keep them technical.
