# LearnChinese — website

The built website for **LearnChinese**, the Mandarin learning app.

Everything here is generated. There is no source code in this repository and
nothing in it should be edited by hand: the next publish overwrites all of it.

The app itself — lessons, artwork, every screen — lives in
[LearnChinese](https://github.com/Amollle/LearnChinese), and the phone app is
built from that same source. To update this website, run this in that
repository:

```bash
./scripts/publish-web.sh
```

Speaking practice is the one part that works only in the phone app; the tone
scoring needs raw audio that a browser does not hand back. Everything else —
lessons, writing, quizzes, stories, the panda, badges and the AI partner —
works here.
