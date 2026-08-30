# Family Fund — Privacy Policy

This repository exists for one reason: to host the privacy policy for the
Family Fund iOS app at a public URL, because App Store Connect requires one
before external TestFlight testing can begin.

**https://thac0derdre.github.io/familyfund-privacy/**

It contains the policy and nothing else. The app itself is a private
repository and deliberately stays that way — it holds one family's real
estate figures.

## Updating

`index.html` is a copy. The source of truth is `docs/privacy-policy.md` in the
app repository, with `docs/privacy-policy.html` written alongside it. When the
policy changes there, copy the HTML over and push:

    cp ../FamilyFund/docs/privacy-policy.html index.html

The page is deliberately self-contained — no external fonts, scripts, images
or stylesheets — so it renders identically wherever it is hosted and makes no
third-party requests when somebody reads it. Please keep it that way.
