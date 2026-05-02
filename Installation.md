# Installation

## Requirements

- [Claude Code](https://claude.ai/code) CLI installed
- Git accessible in your terminal

---

## Install from GitHub

```bash
claude plugins install helix@https://github.com/Thitic9203/helix
```

Verify the install:

```bash
claude plugins list
# helix@https://github.com/Thitic9203/helix  ✓
```

---

## Install as a Local Plugin

Clone the repo and install from local path:

```bash
git clone https://github.com/Thitic9203/helix
claude plugins install ./helix
```

---

## Update

```bash
claude plugins update helix
```

Or if installed locally, pull and re-install:

```bash
cd helix && git pull origin main
claude plugins install .
```

---

## Verify

Open a Claude Code session and type:

```
/helix
```

You should see the phase selection menu.

---

## Uninstall

```bash
claude plugins uninstall helix
```

---

## Troubleshooting

See [[Troubleshooting]] if the install fails or commands don't appear.
