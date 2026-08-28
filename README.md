# first-birthday

A one-page surprise: passcode lock → hundreds of flowers spiralling open from the centre →
the field parts like curtains → her name, your photos, your story, a cake to blow out,
a bouquet to pick, a scratch card, a letter, and a finale that throws hearts everywhere.

Everything lives in `index.html`. No build step, no dependencies, no images required —
every flower on the page is drawn in code, so no two visits look the same.

---

## 1. Make it yours

Open `index.html` and edit the block at the very top marked **EDIT EVERYTHING IN THIS BLOCK**.

| Setting | What it does |
|---|---|
| `passcode` | The digits she types. Any length — the dots on the lock screen adjust to match. |
| `hint` | Appears under the keypad after 3 wrong tries. |
| `hero` | The eyebrow line, the word above her name, her name, and the lines below. |
| `photos` | Filename + caption for each picture. Add or remove rows freely. |
| `timeline` | Your story as moments — each one becomes a card on a flowering vine. |
| `counter` | `since` is the date it all started (`YYYY-MM-DD`) — the page counts up from it live. |
| `reasons` | Each string becomes a face-down flower card she taps to flip. |
| `cake` | Number of candles, the nudge to blow them out, and the message once they're all out. |
| `bouquet` | How many flowers she picks, and what appears when the vase is full. |
| `pop` | The sentence hidden inside the balloons — one word per balloon. |
| `coupons` | The vouchers she can claim. Add or remove rows freely. |
| `secret` | The line hidden under the gold scratch panel. |
| `letter` | The handwritten letter inside the envelope. |
| `finale` | The button text and the last message. |
| `music` | `true` plays a soft generated melody after unlock. Set to `false` for silence. |

### What she actually does on the page

1. **The lock** — flowers drift past, hearts fill in as she types, petals burst off each key.
   Three wrong tries and your hint appears.
2. **The bloom** — flowers open outward from the centre in a spiral, spinning as they go,
   until the screen is full. Then it parts like curtains and stays as a floral border.
3. **Her name** in huge gradient type, inside a slowly turning wreath, with balloons and
   confetti going up behind it.
4. **Photos** — tilted polaroids that lift on hover and open full screen.
5. **Us, so far** — your timeline, each moment marked with a turning flower.
6. **Us, in numbers** — days, hours, minutes and seconds since your date, ticking live.
7. **Cards** — twelve face-down flowers, one line each, petals puff out on every flip.
8. **The cake** — she taps each flame out, smoke curls up, and the wish lands with confetti.
9. **The bouquet** — she picks flowers from the garden and they fly into the vase one by one.
10. **Pop them all** — balloons hiding a word each; popping them all spells out your sentence.
11. **The coupon book** — tear-off vouchers she claims with a tap. Each one stamps itself,
    and her phone remembers which she's used.
12. **The scratch card** — gold foil she rubs off with a finger to find the hidden line.
13. **The letter** — wax seal, the flap opens, handwriting fills the page.
14. **The finale** — hearts, fireworks and confetti across the whole screen, repeatable,
    and a meadow that grows up from the bottom of the page.

Throughout: butterflies drift across, petals fall, a flower rides the scroll bar, the 🎉
button bottom-right throws confetti any time, and **double-tapping anywhere** bursts hearts.

## 2. Add the photos

Drop your images into the `photos` folder and name them `1.jpg`, `2.jpg`, and so on
to match the `photos` list. Any photo that's missing shows a soft placeholder instead
of breaking the page, so it's safe to test before you've added them all.

Resize them to roughly 1200px on the long edge first — it keeps the page fast on mobile data.

## 3. Put it online with GitHub Pages

1. Make the account at **github.com/signup**. The username becomes part of the link,
   so pick something you're happy for her to see.
2. Click **+** (top right) → **New repository**.
   - Repository name: `USERNAME.github.io` — using the *same* username you just signed up
     with (so if the account is `first-birthday`, the repo is `first-birthday.github.io`).
     That exact name is what gives you the short link with no folder on the end.
   - Visibility: **Public** (Pages needs this on a free account)
   - Click **Create repository**
3. On the empty repo page, click **uploading an existing file**.
   Drag in `index.html` **and** the `photos` folder together, then click **Commit changes**.
4. Go to **Settings** → **Pages** (left sidebar).
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)** → **Save**
5. Wait a minute or two, then refresh. Your link appears at the top:

   ```
   https://YOUR-USERNAME.github.io/
   ```

   With the account named `first-birthday`, that's `https://first-birthday.github.io/`.

To change anything later: open `index.html` in the repo, click the pencil icon, edit,
commit. The live page updates within a minute.

## Worth knowing

- **The passcode is a soft lock.** Anyone who views the page source can read it. It's there
  for the moment of the reveal, not for security — don't put anything in here you'd mind
  a stranger seeing.
- **Test the link on your own phone first**, in a fresh browser tab, before you send it.
- **The tab title is 💌** and the repo name is visible in the URL, so the link itself gives
  away roughly nothing.
- Works offline-ish: only the fonts come from the internet. If they fail to load the page
  still reads fine.
- Reduced-motion settings are respected — if she has motion effects turned off on her
  phone, the reveal still works, just calmly.
- **It's heavy on purpose.** Several hundred flowers are drawn live at the reveal. On an
  old phone the bloom may run a touch slower; everything after it is light. If you want it
  lighter, lower the `cap` numbers in `buildField()`.
- **The coupons are stored on her phone only** (in the browser, not on a server). If she
  opens the link on a different device the book is full again — and you'll never see which
  ones she claimed, so ask her.
- **Sound needs her to have tapped something first** — the music starts on unlock, which is
  a tap, so it's fine. The ♪ button bottom-right mutes it.
