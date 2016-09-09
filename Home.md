## hg-fast-export installable as Python package: the entry-point clashes with the script?

I saw your "installable" branch for hg-fast-export at github. I thought of using it, since installing a Python package seems a better way to go (so that it is re-usable from other Python scripts).

But I'm doubt about your decision about [the name for the entry-points](https://github.com/nicktimko/fast-export/blob/7c704dbf9db6c4287b397edfa9b05a36af4c8051/setup.py#L18): there is also the `hg-fast-export.sh` script, which people usually invoke having it installed simply as `/usr/bin/hg-fast-export`. Won't your names for the entry-points, e.g., `hg-fast-export`, clash with the usual filename of this script?

(As I've learned from a reply by email, this is not final and the author is open to suggestions.)