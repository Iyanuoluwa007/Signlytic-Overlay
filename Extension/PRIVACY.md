# Privacy: Signlytic AI browser extension

Covers extension version 0.4.5, released 28 December 2026. Written from the
extension's own source code, which is public in
[Signlytic_AI](https://github.com/Iyanuoluwa007/Signlytic_AI/tree/main/signlytic-extension).
This is a research prototype in beta, not a finished product.

## The short version

- It reads the captions on the page you are watching, and nothing else on the
  page.
- It turns those captions into BSL sign names on your computer. The sentence
  itself is never sent anywhere.
- To show a sign it does not already have, it asks our website for that one
  word. So our website does receive many of the words from your captions, one
  at a time, including names.
- It uses the microphone only if you choose Microphone mode, or in Auto mode on
  a video page with no captions. When it does, Chrome sends what the microphone
  hears to Google to be turned into text. That is how speech recognition works
  in Chrome, and we do not control it.
- There is no account, no advertising and no analytics in the extension. We do
  not build a profile of you, and we do not sell or share anything.

## What it reads

**Captions.** On YouTube, BBC iPlayer, Netflix, Amazon Prime Video, Channel 4,
Disney+ and Apple TV+, it reads the text inside the caption box. On any other
site it looks for page elements whose names contain "subtitle" or
"caption-window" and reads the text inside those. It watches the page for
changes so that it notices when a new caption appears, but the only text it
reads is the caption text.

**The address of the page.** It looks at the site name (for example
`youtube.com`), and on Amazon and the BBC at the start of the page's path, to
choose the right caption box, to decide whether the page is a video page, to
skip browser pages such as `chrome://`, and to honour the list of sites you
have told it to leave alone. It does not keep or send a record of the pages you
visit.

**The microphone,** only in the cases listed under "The microphone" below.

It does not read passwords, forms, messages, cookies, your browsing history or
anything you type, except text you type into its own box in Manual mode.

## What leaves your computer

| What | Where it goes | When |
|------|---------------|------|
| One word at a time, as a BSL sign name such as `MEETING` | Our website, `signlytic-ai-website.vercel.app` | When a caption contains a word whose sign is not among the 192 built into the extension and has not been fetched before |
| A request for the 3D avatar | Our website | The first time you use 3D mode. It is then kept on your computer |
| A request for two fonts | Google Fonts | When the signing panel or the settings popup opens |
| Sound from your microphone | Google, through Chrome's speech recognition | Only while the microphone is in use |

Some detail on the first row, because it matters most:

- Small words such as "the" and "is" are dropped before anything is looked up,
  and words are reduced to their root ("making" becomes `MAKE`).
- A sign that has been fetched once is saved on your computer and not asked for
  again.
- A word with no sign, which includes most names, is asked for every time it
  appears. It is then fingerspelled.
- The request does not say which website you were on or what you were watching.
  It is made by the extension's own signing panel, not by the web page, so the
  browser labels it with the extension's address rather than the page's. It
  does carry what every web request carries: your IP address and your browser
  type.
- Our own code on the website does not record who asked for which word. The
  website is hosted by Vercel, which, like any web host, handles your IP
  address in order to answer and may keep request logs for a time.

If a word has no sign on our website, the extension also asks
`localhost:8000`, which is your own computer. That only does anything if you
run the Signlytic software yourself.

Nothing else is sent. If you click the feedback link, Google Forms opens in a
new tab, and what you write there goes to Google and to us.

## The microphone

The extension uses the speech recognition built into your browser, set to
British English. In Chrome, that service sends the audio to Google, and
Google's own privacy policy applies to it. We never receive the audio. The
extension receives only the text that comes back, and treats it exactly like
caption text.

Chrome asks your permission before a website can use the microphone, and
remembers your answer for that website.

The microphone is used:

- in **Microphone** mode, on every page where the panel is showing;
- in **Auto** mode, which is the default, only on video pages, and only when no
  captions have been found within about 5 seconds. The video pages are YouTube,
  BBC iPlayer, Netflix, Prime Video on Amazon, Channel 4, Disney+, Apple TV+,
  Vimeo, Twitch and Dailymotion. On Amazon and the BBC only the video pages
  count, not shopping or news.

It is never used in **Captions** mode or **Manual** mode, never on any other
website in Auto mode, and never while the extension is switched off.

## What is stored on your computer

- Your settings (2D or 3D, avatar, position, size, speed, caption source, on or
  off) and the list of sites you have excluded. These use Chrome's synced
  storage, so if you have Chrome sync turned on they are saved to your Google
  account and follow you to your other computers.
- Signs that have been fetched, and the 3D avatar, so they do not have to be
  downloaded again.
- For each signing panel, a random code that lets the panel tell the
  extension's messages apart from the web page's. The panel deletes it as soon
  as it has read it, and it is never sent anywhere.

Caption text and microphone text are held in memory only for as long as it
takes to sign them. They are not saved.

Removing the extension from Chrome deletes all of it.

## Permissions, and why

| Chrome permission | Why it is asked for |
|-------------------|---------------------|
| Read and change data on all websites | Captions can be on any website, so the extension has to be able to look for them on any page, and to place the signing panel there |
| `storage` | To save your settings and your excluded sites |
| `tabs` | To read the address of a tab, for the reasons under "The address of the page" |
| `webNavigation` | To remove the signing panel when you leave a page |

Version 0.4.4 also asked for `activeTab` and `scripting`, which it never used.
Version 0.4.5 no longer asks for them.

## How to limit what it does

- Switch it off in the popup. It then adds nothing to any page and uses
  nothing, including on pages you open afterwards, until you switch it back on.
- Choose **Captions** or **Manual** in the popup if you never want the
  microphone used.
- Use **Exclude this site** on any site where you do not want it.
- In Chrome, open `chrome://extensions`, choose Details for Signlytic, and set
  "Site access" to "On click" or to specific sites. The extension then runs
  only where you allow it.

## Fixed in 0.4.5

We would rather tell you than have you find out. Version 0.4.4 had these
problems, and you should update if you still have it:

1. **The off switch only removed the panel from the page you were on.** Pages
   opened afterwards still got the panel and looked for captions, and in Auto
   mode tried the microphone.
2. **In Auto mode the microphone was tried on every kind of website,** not only
   on video pages, when no captions were found. On a site you had already
   allowed to use the microphone, such as a video-call site, it could start
   without Chrome asking again.
3. **Any website could send the signing panel commands.** A page could close
   the panel, add itself to your excluded sites, or make the panel sign text of
   its choosing. The extension now obeys these commands only from its own
   panel. A web page can still see the panel's size and position, and when it
   is moved, closed or told to leave the site, as it could before. It cannot
   see the captions being signed, what you said or typed, or your other
   settings.
4. Two permissions were asked for and not used, as listed above.

## Checking this yourself

The source is public, and the files are short: `content_script.js` reads the
captions, `overlay/overlay.js` looks up the signs, and `background.js` passes
messages between them. To see every request the extension makes, open Chrome's
developer tools on the signing panel and watch the Network tab while a
captioned video plays.

The 0.4.5 zip can be rebuilt from the source and checked against the download;
how is in
[RELEASING.md](https://github.com/Iyanuoluwa007/Signlytic_AI/blob/main/docs/RELEASING.md).

## Changes to this statement

This statement describes one version of the extension. When a release changes
what the extension reads, sends or stores, this page is updated in the same
release. Its history is in this repository.

## Questions

Open an issue in [Signlytic-Overlay](https://github.com/Iyanuoluwa007/Signlytic-Overlay/issues),
or report a security problem privately through the repository's Security tab.
