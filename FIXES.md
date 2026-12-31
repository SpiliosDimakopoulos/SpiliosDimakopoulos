# Merged fixes

Bugs I fixed in projects I did not write. Each line says what went wrong and links to the merged pull request.

## Wrong results without an error

- **[Prefect #24681](https://github.com/PrefectHQ/prefect/pull/24681)**: cancelling a parent flow could overwrite the state of a subflow that had just finished, so a completed run was recorded as cancelled.
- **[fastavro #968](https://github.com/fastavro/fastavro/pull/968)**: on Windows, datetimes without a time zone were stored as if they were UTC. Linux and macOS took them as local time.
- **[FLINT #3081](https://github.com/flintlib/flint/pull/3081)**: two special functions could return a wrong value with a small error bound, when a parameter was zero or a negative integer.
- **[Doxygen #12528](https://github.com/doxygen/doxygen/pull/12528)**: Python methods called through their class, like `A.say()`, were missing from the call graphs.
- **[every_eval_ever #413](https://github.com/evaleval/every_eval_ever/pull/413)**: 17,311 of 33,028 MTEB result files stated a dataset revision that differed from the published one. The records now carry both.
- **[bergson #632](https://github.com/EleutherAI/bergson/pull/632)**: attribution scores changed when a FAISS index was used, because the inverse Hessian was applied twice.
- **[fairlearn #1868](https://github.com/fairlearn/fairlearn/pull/1868) and [#1871](https://github.com/fairlearn/fairlearn/pull/1871)**: with unsigned integer labels, 0 minus 1 became 255. In one example an error rate of 0.5 came out as 64.

## Hangs, crashes and files that cannot be written

- **[Scalene #1196](https://github.com/plasma-umass/scalene/pull/1196)**: profiling a program that uses `multiprocessing.Pool` could hang at the end, if a signal arrived while the profiler was waiting for a thread. This is the most common cause I found, not the only one.
- **[ImageMagick #9318](https://github.com/ImageMagick/ImageMagick/pull/9318)**: photos from some Samsung Galaxy phones could not be converted to PNG.
- **[GTSAM #3117](https://github.com/borglab/gtsam/pull/3117)**: searching for the best solutions of a discrete problem crashed on ordinary graphs, for example one with a single factor between two variables.
- **[libtorrent #9518](https://github.com/arvidn/libtorrent/pull/9518)**: a torrent whose v1 and v2 hashes disagree could crash the program while another piece was still being checked.
- **[wxPython #3070](https://github.com/wxWidgets/Phoenix/pull/3070)**: each time a saved window layout was loaded, a minimized pane left one more toolbar behind.
- **[bergson #633](https://github.com/EleutherAI/bergson/pull/633)**: computing the influence of output tokens failed on a GPU for models in half precision.

## Tests

- **[coverage.py #2480](https://github.com/coveragepy/coveragepy/pull/2480)**: a test could fail because it also counted work done for coverage.py's own files.

## Language and citations

- **[hunspell #1201](https://github.com/hunspell/hunspell/pull/1201)**: correct compound words could be marked as misspelled when the same ending fits two stems. Common Korean words were affected.
- **[CSL locales #457](https://github.com/citation-style-language/locales/pull/457)**: the Greek terms for citations. The word used for a film director meant the head of an organisation, and most of the terms still in English are now translated.

## Projects where I can push

- [tomlkit](https://github.com/python-poetry/tomlkit), the library Poetry uses to edit Python project files.
- [go-noto-universal](https://github.com/satbyy/go-noto-universal), Noto fonts merged into single files.
- [rhandsontable](https://github.com/jrowen/rhandsontable), editable tables for R and Shiny.
- [xml2lua](https://github.com/manoelcampos/xml2lua), converts XML to Lua tables and back.

[All merged pull requests](https://github.com/search?q=author%3ASpiliosDimakopoulos+is%3Apr+is%3Amerged&type=pullrequests)
