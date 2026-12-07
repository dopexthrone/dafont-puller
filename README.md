# DaFont Puller

I built this to keep a searchable copy of DaFont's listings on my computer. It saves font names, themes, licence labels, source links, and available designer credits in SQLite. Stop it with Ctrl-C and run the same command to pick up where it left off.

## Try it

Requires Python 3.9 or later. Run these commands from the repository root.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python puller.py index --theme 501 --pages 2
python puller.py status
```

That indexes up to two pages of Sans serif fonts. Run `python puller.py index` for the full catalogue. The default location is `~/DaFont/catalog.sqlite`. Pass the same `--output DIRECTORY` to each command to use a different directory, and run one indexer per directory.

An older catalogue keeps its records and resets the page checkpoints once to backfill designer credits. Run `index` again for that pass.

## Font files

DaFont's [download policy](https://dl.dafont.com/robots.txt) disallows automated ZIP downloads. Use the source links in the catalogue to get those archives manually. The `pull` command checks that policy before requesting an archive.

On Linux, `foundry.py` can import desktop fonts from reviewed sources listed by their publishers. It needs Fontconfig and an authenticated GitHub CLI for public API reads. Replace `/path/to/font-library` with your library folder.

```sh
python puller.py index --output /path/to/font-library/downloads/DaFont
python foundry.py --library /path/to/font-library
```

It writes the files and terms under `downloads/Foundry editions/batch/` and records their sources, versions, and hashes in `progress.sqlite`. Ambiguous matches stay in the decisions table. A publisher's revision and a DaFont download's revision can differ.

## License

The tool is [MIT-licensed](LICENSE). Each font comes with its author's terms.
