# first-birthday

A one-page surprise: passcode lock → flowers spiralling open from the centre → the field parts like curtains → your message, photos, cards and a letter.

Everything lives in `index.html`. No build step, no dependencies.

---

## 1. Make it yours

Open `index.html` and edit the block at the very top marked **EDIT EVERYTHING IN THIS BLOCK**.

| Setting | What it does |
|---|---|
| `passcode` | The digits she types. Any length — the dots on the lock screen adjust to match. |
| `hint` | Appears under the keypad after 3 wrong tries. |
| `hero` | The eyebrow line, the word above her name, her name, and the two lines below. |
| `photos` | Filename + caption for each picture. Add or remove rows freely. |
| `reasons` | Each string becomes a face-down flower card she taps to flip. |
| `letter` | The handwritten letter inside the envelope. |
| `finale` | The button text and the last message. |
| `music` | `true` plays a soft generated melody after unlock. Set to `false` for silence. |

## 2. Add the photos

Drop your images into the `photos` folder and name them `1.jpg`, `2.jpg`, and so on
to match the `photos` list. Any photo that's missing shows a soft placeholder instead
of breaking the page, so it's safe to test before you've added them all.

Resize them to roughly 1200px on the long edge first — it keeps the page fast on mobile data.

## 3. Put it online with GitHub Pages

1. Make the account at **github.com/signup**. The username becomes part of the link,
   so pick something you're happy for her to see.
2. Click **+** (top right) → **New repository**.
   - Repository name: `first-birthday`
   - Visibility: **Public** (Pages needs this on a free account)
   - Click **Create repository**
3. On the empty repo page, click **uploading an existing file**.
   Drag in `index.html` **and** the `photos` folder together, then click **Commit changes**.
4. Go to **Settings** → **Pages** (left sidebar).
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)** → **Save**
5. Wait a minute or two, then refresh. Your link appears at the top:

   ```
   https://YOUR-USERNAME.github.io/first-birthday/
   ```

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
