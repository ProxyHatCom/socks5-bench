# AGENTS.md — socks5-bench

**What it does:** CLI benchmark / health check for SOCKS5 proxies: latency p50/p95, success rate, IP rotation, JSON export, YAML/JSON config. Vendor-neutral. Python >= 3.10. A static web demo lives in `docs/`.

## Install / run
```bash
pipx install socks5-bench     # fallback: pipx install git+https://github.com/ProxyHatCom/socks5-bench.git
socks5-bench check -p user:pass@host:1080            # quick health check
socks5-bench bench -p host:1080 -n 10 -j 3 -o out.json   # rounds, concurrency
socks5-bench rotate -p host:1080 -n 20 -j 5          # IP rotation test
socks5-bench run                                     # interactive
socks5-bench check -c config.yaml                    # see config.example.yaml
```
`python -m socks5_bench` works too.

## Develop
```bash
python -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]"
python -m pytest -q           # offline, no network needed
python -m build
```

## Traps
- Tests must stay offline: never probe real proxies or targets.
- Sticky `-sid-` on a ProxyHat gateway saturates at ~4-5 parallel tunnels (SOCKS5 error 0x01): keep `-j` low or use a unique sid per worker; a single manual test falsely passes. A city target needs a region.
- Traffic units: 1 GB = 10^9 bytes.
- `.gitignore` ignores `*.json` (result exports); only `config.example.json` is tracked.
- Version lives in both `pyproject.toml` and `socks5_bench/__init__.py`; bump both. Release = push tag `vX.Y.Z` (PyPI trusted publishing).
