<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://cernovale-studio-review.workspace-390700.chatgpt.site/assets/brand-v03-reverse.svg">
  <img alt="Cernovale" src="https://cernovale-studio-review.workspace-390700.chatgpt.site/assets/brand-v03-primary.svg" width="260">
</picture>

# Test execution evidence across pytest and Node.js

**Cernovale · Current repository maintenance**

Originally released as a TEN technical research note on 23 December 2026 (v0.1.0). The repository is now maintained under the Cernovale identity. The original TEN research attribution, experimental protocols, dates, numerical results, citation, license and checksum-verified artifacts remain unchanged. The logo above reflects current maintenance only; it does not retroactively attribute the experiments to Cernovale.

A successful test-runner exit alone does not establish that an externally specified closed set of tests executed successfully. This exploratory study compares acceptance rules across controlled synthetic pytest and Node.js panels. It is not peer-reviewed research, a security proof, a production integration or an AI model benchmark.

## Verified study preview

![Visual summary of 42 matching checksums, 200 corrected receipts, 36 excluded receipts, and panel-specific false acceptance counts](verification-preview.jpg)

Blender-rendered visual summary of the frozen receipt verification and reported per-family/round results; these counts are not pooled or estimates of production failure rates. See the original report for gate definitions.

## Research and reproduction

- [Original frozen README and full replay instructions](../README.md)
- [Research note and results](../REPORT.md)
- [Provenance and data schema](../PROVENANCE.md)
- [Imported Node test-definition identity follow-up](../node-origin/README.md)

Verify the released receipt data from the repository root (Python 3.12+):

```sh
sha256sum -c SHA256SUMS
python3 verify.py
python3 -m unittest discover -s tests -v
```

The original release files remain covered by [SHA256SUMS](../SHA256SUMS). This repository overview is a separate, post-release maintenance document outside that frozen manifest.

## License and citation

See the original [MIT license](../LICENSE) and [citation metadata](../CITATION.cff). The Cernovale logo is displayed as a brand identifier from the current official website; this overview grants no additional trademark or logo rights.

[Current Cernovale website](https://cernovale-studio-review.workspace-390700.chatgpt.site/)
