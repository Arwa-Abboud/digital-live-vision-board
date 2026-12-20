# My Digital Live Vision Board ♡

*Dream it. Plan it. Become it.*

A free, private, one-page vision board and yearly goals tracker that lives in your browser. Answer a short questionnaire and the page builds your personal dashboard: your word for the year, your big goal, a photo vision board, habits, savings, small wins, a gratitude tree, a life balance wheel and monthly reflections.

It was made by **Arwa Abboud** for her vision board workshops, and is shared here as a template anyone can use.

**Live page:** https://arwa-abboud.github.io/digital-live-vision-board/

![The vision board tab: a full collage of photos and words](docs/vision-board.jpg)

---

## A look inside

| My dashboard | On your phone |
|---|---|
| <img src="docs/dashboard.jpg" alt="The dashboard: main goal, life balance wheel, goals with progress bars, daily reminder, gratitude tree, habits, savings jar, small wins, gallery and monthly reflection" width="480"> | <img src="docs/phone.jpg" alt="The vision board and dashboard on a phone" width="420"> |

**My questionnaire** fills the whole page from your answers:

<img src="docs/questionnaire.jpg" alt="The questionnaire tab" width="700">

The page opens with example entries (a made-up attendee called Sara) so you can see how it looks when it's full.

---

## What's inside

- **My questionnaire.** Answer once and press **Fill my page**. Everything can be edited later.
- **My dashboard.** Main goal and milestones, goals with a progress bar you slide from 0 to 100% (and a 💭 "If I fall behind" plan for each), a life balance wheel with month-by-month history, habits with streaks, a savings jar, small wins, a gallery, monthly reflections (Dec 2026 to Dec 2027), a daily gratitude tree, and a daily Quran, hadith or quote reminder.
- **My vision board.** Upload or paste photos (for example from Pinterest), crop, rotate, resize and add words on several lines. The board stays locked until you press **✎ Edit my board**, so nothing moves by accident.
- **Save my board ⤓.** Download your board as a picture, a phone wallpaper or a printable A4 PDF.
- **Five colour styles and four page fonts.**
- **Phone friendly.** Use "Add to Home Screen" to keep it like an app.

## Why use it

- **Free**, with no account to create on this website.
- **Private by design.** No server, no database, no tracking. Your entries never reach the author.
- **Your data, your Google Drive.** Optional sync keeps your board on all your devices through your own Google account.
- **Instant saving.** Every change is saved in your browser straight away.
- **Easy to reuse.** One HTML file plus pictures. Fork it, change the colours or words, and host your own copy on GitHub Pages for free.
- **Tested in real life**, in live workshops, on phones and laptops.

---

## How to use it

1. Open the live page.
2. The page starts with example entries so you can see how it works. Go to **My questionnaire**, answer the questions, tick "Remove the sample entries", and press **Fill my page**.
3. Open the **Vision board** tab, press **✎ Edit my board**, and add photos and words. Press **✓ Done editing** when you finish.
4. Come back any day to tick habits, move your goal bars, add wins and write reflections.
5. Press **Save my board ⤓** to keep a picture or PDF of your board.

Your entries save in this browser automatically. If you only use one device, you can stop here.

### Keep your board on all your devices (optional)

1. Press **☁ Connect Google Drive** under the tabs.

   <img src="docs/connect-google.jpg" alt="The Connect Google Drive button under the tabs" width="480">

2. Sign in with **your own** Google account and allow access. Google will say the page can "see, create and delete its own configuration data in your Google Drive". That is a small hidden app folder that only this page can use. It **cannot** see any of your other Drive files.
3. Your board is saved there. On your other phone or computer, open the page, press **Connect Google Drive** with the same account, and your board appears.
4. After that it syncs by itself when you make changes. Press **↻ Sync now** any time.
5. To stop, press **Disconnect**. To delete the saved copy completely, open Google Drive → Settings ⚙ → **Manage apps** → find this app → **Delete hidden app data**.

Tip: private or incognito windows forget everything when closed. If you connected Google Drive, just connect again to bring your board back.

---

## Make your own copy (for people who fork this repo)

### 1. Put it online with GitHub Pages
1. Fork or copy this repository.
2. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. After a minute your page is live at `https://<your-username>.github.io/<repo-name>/`.

The page works without the next step. Only the Google Drive button needs it.

### 2. Turn on Google Drive sync with your own Google client ID
A client ID only tells Google which website is asking. It is not a secret and gives you no access to anyone's data.

1. Go to https://console.cloud.google.com/ and create a new project (for example "Vision board").
2. **APIs & Services → Library**: search **Google Drive API** and press **Enable**.
3. **Google Auth Platform** (also called **OAuth consent screen**):
   - Audience / user type: **External**.
   - Add the app name, a support email and a developer contact email.
   - Under **Data access**, add the scope `https://www.googleapis.com/auth/drive.appdata`. It is a non-sensitive scope, so Google does not need to review your app.
   - Under **Audience**, press **Publish app** so anyone can sign in. While it says "Testing", only test users you list can.
4. **Clients** (or **Credentials → Create credentials → OAuth client ID**):
   - Application type: **Web application**.
   - **Authorised JavaScript origins**: `https://<your-username>.github.io` (no path, no slash at the end).
   - Press **Create** and copy the **Client ID**. It ends in `.apps.googleusercontent.com`.
5. Open `config.js` and paste it:
   ```js
   window.VB_GOOGLE_CLIENT_ID = '1234567890-abc.apps.googleusercontent.com';
   ```
6. Commit, reload your page, and **☁ Connect Google Drive** now works.

### 3. Make it yours
- Text, themes and fonts are in `index.html`.
- Sample photos are in `vb/` and `lib/`; reminder images are in `ar/`.
- Please keep the credit line in the footer (see below).

---

## Privacy and disclaimer

- **This website keeps no data.** There is no server, no database, no analytics and no tracking. The author never sees, collects, stores or shares anything you type or upload.
- What you enter stays **in your own browser on your own device**, and, only if you choose to connect it, **in a hidden app folder in your own Google Drive** that only you can reach.
- Google sign-in is handled by Google itself. The page never sees your password.
- Clearing your browser data erases the copy on that device. Without Google Drive there is no other copy, so save your board as a picture from time to time.
- This is a personal reflection and planning tool. It is not medical, psychological, financial or religious advice.
- It is provided "as is", without warranty. The author is not responsible for lost data or for how the page is used.

---

## Credit and shout-out ♡

This template is free to use, share and adapt. If you use it for yourself, a workshop, a class or a client, please:

- **Keep the footer credit:** "This live digital vision board is built by Arwa Abboud."
- **Give a shout-out** and tag Arwa when you share your board or your own version.
- Need help building your own dashboard? Email [arwa@eltor.co](mailto:arwa@eltor.co).
- ⭐ **Star this repo** so others can find it.

It means a lot and helps free work like this keep going. Thank you!

## Photo credits
Sample photos from [Unsplash](https://unsplash.com), free to use under the Unsplash License.

---

Built with love by **Arwa Abboud**.

## License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): free to use and adapt, including commercially, as long as you credit Arwa Abboud. Unsplash photos stay under the Unsplash License. See [LICENSE](LICENSE).
