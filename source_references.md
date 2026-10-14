# Source References

This page consolidates all external sources, references, and research materials consulted during the development of the Endfield_FineWine project. These references are organized by topic to facilitate easy navigation and verification of the technical claims made throughout the documentation.

## Organization

The references are grouped into the following thematic sections:

1. **ACE anti-cheat & Endfield** - Sources related to the Anti-Cheat Expert system and Arknights: Endfield specifics
2. **dw-proton / GE-Proton / Wine ntoskrnl patches** - References to the dw-proton project and related Wine patches
3. **CrossOver Wine architecture & building** - Documentation about CrossOver's Wine implementation on macOS
4. **Swapping into CrossOver / code-signing / SIP** - Resources about modifying CrossOver applications
5. **Graphics: GPTK / D3DMetal / DXMT / DXVK** - Graphics backend technologies used in the project
6. **Rosetta 2 & Wine detection** - Information about Apple's Rosetta 2 translation layer and Wine detection mechanisms
7. **The user's original research notes** - Initial research materials that seeded the project

## Usage Guidelines

### Accessing Blocked Resources

Some sources are marked with a ⚠️ symbol indicating they are hosted behind:
- Anubis proof-of-work walls (requiring manual browser interaction)
- HTTP 403 errors blocking automated fetchers

For these resources, please access them directly through a web browser as indicated in the notes.

### Confidence Levels

Throughout the project documentation, confidence levels are tagged inline as:
- `[confidence: high]` - Well-verified through multiple sources or direct testing
- `[confidence: medium]` - Reasonably supported but may have some limitations
- `[confidence: low]` - Preliminary or speculative information requiring further verification

### Caveats and Verifier Notes

Certain claims are accompanied by:
- `⚠️ VERIFIER CAUTION` - Indicates where adversarial fact-checking has downgraded, corrected, or refuted the original research finding
- `macOS-specific unknowns` - Marks claims where primary evidence is from Linux/Proton and macOS behavior is inferred rather than measured

## Citing References

When referencing these sources in discussions, issues, or pull requests, please use the following format:

```html
[Source Description](URL)
```html

For example:
- GE-Proton issue #433 — <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
- dw-proton fix commit — <https://dawn.wine/dawn-winery/dwproton/commit/b816be4890
