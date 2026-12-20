# SukritiPortfolio

Hugo source for https://thatsuks.github.io/

This repository is the project. The live site is a second repository, `thatsuks/thatsuks.github.io`, checked out next to this one. They are not submodules. `./site publish` builds this project and pushes only the generated files to that second repository.

## Once, on a Mac

```sh
brew install hugo git
mkdir -p ~/src && cd ~/src
git clone https://github.com/thatsuks/SukritiPortfolio.git
git clone https://github.com/thatsuks/thatsuks.github.io.git
cd SukritiPortfolio
chmod +x site
```

Git must be allowed to push to both repositories as `thatsuks`. Sign in on the Mac with GitHub CLI or a personal access token. Do not put the token in this repository.

In each checkout, set the author for that folder only:

```sh
git config user.name "Your Name"
git config user.email "you@example.com"
```

`brew install hugo` is the extended build. Themes that use SCSS need it.

## Try a theme

```sh
./site check
./site theme add PaperMod https://github.com/adityatelange/hugo-PaperMod
./site theme use PaperMod
./site preview
```

Preview is only on this Mac, at http://127.0.0.1:1313/ . Drafts are included. Ctrl-C stops it.

Another theme, when you want to compare:

```sh
./site theme add Ananke https://github.com/theNewDynamic/gohugo-theme-ananke
./site theme use Ananke
./site preview
```

`theme use` only changes which installed theme is active. The others stay in `themes/`, which git ignores. The choice is recorded in `hugo.toml`. To get the same themes on another machine, `./site theme sync` reads `themes.txt` and clones any that are missing.

## When the preview looks right

```sh
./site save "Use PaperMod"
./site publish "Use PaperMod"
```

`save` commits and pushes this source repository. It does not update the website.

`publish` builds without drafts, copies the result into the sibling `thatsuks.github.io` checkout, commits there, and pushes. GitHub Pages then serves https://thatsuks.github.io/ from that repository. A `CNAME` file already in the static checkout is left in place.

Remove `draft: true` from a post before you expect `publish` to include it.
