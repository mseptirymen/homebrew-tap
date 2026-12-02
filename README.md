# Homebrew tap for Pick Me

Homebrew 7 and later require trusting a third-party tap before its formulae will load:

```sh
brew trust mseptirymen/tap
brew install mseptirymen/tap/pick-me
```

`Formula/pick-me.rb` is generated from
[mseptirymen/pick-me](https://github.com/mseptirymen/pick-me), where it lives at
`packaging/homebrew/pick-me.rb`. Edits made here are overwritten on the next release; change
it upstream instead.
