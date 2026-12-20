# Nearblack

Sparse idle HUD. **Stay Dark Stay On** on one tab. **MFS Lab** on the other.

Live app: https://nearblack.grok.me/

Specs are typical SKUs, not a wattmeter.

## Install on any machine (Windows, Mac, Linux)

### A. Install as an app (no terminal)

1. Open the app in **Chrome** or **Edge**.
2. Click **Install** in the header, or use the browser menu: **Install app**.
3. **Safari (Mac):** Share → Add to Dock. **iPhone/iPad:** Share → Add to Home Screen.

### B. Run from this repo

Needs [Node.js 22](https://nodejs.org/).

```bash
git clone https://github.com/AdventureNLearn/nearblack.git
cd nearblack
npm install
npm run dev
```

```bash
npm run build
npm run preview
```

## Surfaces

**Stay Dark Stay On** — frozen HUD. Black field, sparse clock, slow drift.

**MFS Lab** — Merciless · Fearless · Savage. 25 stock laptops (A–Z), plus saveable custom simulations. Crank Idle → Maxed. Modules shed when the HUD would fight the GPU.

## Honest limits

This is a web HUD lab. It does not yet hook Windows `SetThreadExecutionState` or a real sensor. Watts are simulated so you can test the policy on any machine.

The lab event log was stripped from production. Snapshot lives in [`archive/event-log.md`](archive/event-log.md).

## License

[MITNC-1.0](LICENSE-MITNC) (LicenseRef-MITNC-1.0) for eligible original software. Historical MIT terms: [LICENSE](LICENSE).

MITNC-1.0 applies solely to eligible original application software and technical tooling to the extent AdventureNLearn holds relicensing rights. Creative IP, artwork, branding, media, archived event logs, contributor-owned material, imported software and data, upstream licenses, dependencies and third-party notices retain their existing rights and permissions and are excluded from relicensing. Previously granted MIT rights remain unaffected. Confidential material is excluded. Existing privacy, governance and simulation accuracy safeguards remain unchanged. This licensing change does not authorize disclosure or deployment.
