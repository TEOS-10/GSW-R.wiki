# Checklist for CRAN release

The following items should be checked by the main release developer (DK, presently) as the steps are done. Once a CRAN release is made, they should all be unchecked.

* [x] look at `DESCRIPTION` and `NEWS` carefully. In `DESCRIPTION`, is the version number higher than that on CRAN, and is the the same as today's date? In `NEWS`, are new items listed in `NEWS`?
* [x] examine `cran-comments.md` and think about whether things need to be updated (e.g. `NUMBER` of packages). **IMPORTANT** it's not clear to DK whether we are meant to alter this file, or whether ``devtools::release`` is meant to do that.
* [x] build and check locally
* [x] rebuild and recheck `oce` and `ocedata` locally
* [x] (DK only): rebuild OAR textbook
* [x] ``rhub::check()`` ... this takes about 5min
* [ ] ``rhub::check_for_cran()`` ... this can take an hour, and you should be in an interactive session whilst doing it
* [ ] ``devtools::build_win(version="R-release")`` ... the results usually get emailed back within an hour or two
* [ ] ``devtools::build_win(version="R-devel")`` ... same timing as previous
* [ ] think about all of the above, and give yourself time to decide if you *really* want to do a release. CRAN is not happy to get frequent updates, but if they say "ASAP", get a wiggle on.
* [ ] release using ``devtools::release``. Note that this does a lot of testing and evaluation. You'll need to set aside an hour at the computer, to go through the steps.

