# On-Form

[Open On-Form](https://trynabe.github.io/On-Form/)

Type a name, bio, or caption and preview it in 40 Unicode styles. Select a preview to copy the full text, even when the card only shows the beginning.

## Try it

1. Replace `Hello World` with your text.
2. Browse the 10 recommended styles or choose **All 40 styles**.
3. Select a card to copy the result and paste it into another app.

For example, `On-Form` becomes `𝙾𝚗-𝙵𝚘𝚛𝚖` in Monospace. For Thai text, try **Decorative** to add symbols such as `✦ สวัสดี ✦`.

The interface supports English and Thai. Text is processed in your browser. Your language preference is saved locally.

## Run locally

Open `index.html` in a browser, or run the following command from the repository root and visit [localhost](http://localhost:4323/).

```sh
python -m http.server 4323 --bind 127.0.0.1
```

## Deployment

GitHub Pages serves the root of the `main` branch. The site is self-contained in `index.html` and requires no build step.

## Fonts

The interface uses [Noto Sans Thai](https://github.com/notofonts/thai) and [Space Grotesk](https://github.com/floriankarsten/space-grotesk). Their SIL Open Font License notices are included in `index.html`.
