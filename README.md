# mundi-dev/.github

Organization profile for [github.com/mundi-dev](https://github.com/mundi-dev). GitHub shows `profile/README.md` on the organization page, to everyone: keep it free of private repository names, hostnames, IP addresses and customer names.

The masthead art in `profile/readme/` comes from the Infomundi website repository's README renderer, with the Mundi mark from `mundi-dev/landing-page`. Redo it from a `mundi-dev/website` checkout:

```bash
python3 design/readme/render.py masthead --out <this repo>/profile/readme --title "Mundi" --logo <landing-page checkout>/assets/logo-mundi.svg --kicker "mundi-dev" --right "mundi.dev.br" --deck "Software house in Recife, Brazil: internal systems, pentest and Infomundi."
```

The profile README loads its images by absolute `raw.githubusercontent.com` URL on `main`, so a renamed file needs its URL updated too.
