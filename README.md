# XMR Seed Helper

Validate Monero 25-word mnemonic seed phrases, recover a single missing word, and check a self-created seed for validity - instantly, privately, for free.

Everything runs locally in your browser (pure JS CRC-32 + Monero seed checksum logic). No upload, no server, no tracking, no ads, no dependencies. Works fully offline once loaded - ideal for air-gapped use.

## Security notice

Never enter a seed phrase holding real funds into an online tool. Download [`xmr-seed-helper.html`](./xmr-seed-helper.html) and open it on an air-gapped, offline machine for anything that matters.

This tool is for emergencies only - memorizing a seed for a border crossing, or recovering an incomplete paper seed. Hardware wallets are your friend. Always.

## Usage

Download [`xmr-seed-helper.html`](./xmr-seed-helper.html) and open it in any modern browser. That's it - no install, no build step, no internet connection required.

- **Validate** - checks a full 25-word phrase against the Monero CRC32 checksum
- **Recover** - leave exactly one word blank to find every word that produces a valid checksum for that position
- **Create** - enter 24 words, word 25 (the checksum) is computed automatically; invalid word triplets are flagged

## Online version

A hosted, always up-to-date version of this tool is available at [ascend-digital.net/tools/xmr-seed-helper](https://ascend-digital.net/tools/xmr-seed-helper/), available in many other languages, alongside other privacy-first browser tools (image conversion, steganography, and more).

## License

GPL-3.0 - see [LICENSE](./LICENSE).
