# Putting Admission Unwrapped online

The site is two files, `index.html` and `privacy.html`. No server, no build step, no AI key.

## 1. Host it
Upload both files to GitHub Pages, Netlify, Vercel or Cloudflare Pages. You need an https address before step 2.

### Changing the link
On GitHub Pages the link ends in the repository's name. Go to the repo's Settings, General, and rename it to `admission-unwrapped`. The site then moves to `https://YOURNAME.github.io/admission-unwrapped/`. The old link stops working, so share the new one. In Google Cloud, update the app name, home page and privacy policy link. The JavaScript origin stays the same.

## 2. Set up Google (console.cloud.google.com)
1. Create a project. Copy its **project number** (not the project ID).
2. Enable the **Google Drive API** and the **Google Picker API**.
3. On the OAuth consent screen, choose **External**. Add an app name, your email and your privacy policy link (your site's address followed by `privacy.html`). Add only this scope: `https://www.googleapis.com/auth/drive.file`
4. Create an **OAuth client ID** of type Web application. Under Authorized JavaScript origins, add your site's address, such as `https://yourname.github.io` (no path, no trailing slash).
5. Create an **API key**. Restrict it to websites, and allow both your site's address and `https://docs.google.com/*`. Restrict it to the Picker and Drive APIs.
6. Publish the app (Audience, then Publish app). While it is in Testing, only people you list by email can sign in.

## 3. Paste three values
Near the bottom of `index.html`:

```js
const CONFIG = { clientId: "", apiKey: "", projectNumber: "" };
```

The client ID and API key are visible to visitors. That is normal for browser apps, and the website restrictions are what protect them. Never put a client secret in this file.

When you replace `index.html` with a newer version, copy your filled-in `CONFIG` line into the new file first. The new file ships with it empty.

### Adding schools
Right under `CONFIG` is a `SCHOOLS` list of counselors whose docs get picked automatically. It starts with Woodside Priory. Add a line per school:

```js
"Another School": { domain: "example.org", people: ["name1", "name2"] },
```

With two or more schools, visitors get a menu. Anyone can also type different emails on the site.

### Finding essays automatically
`const AUTO_FIND = false;` is right under the schools list. While it's off, visitors select docs in Google's own window, then the site ranks them by edits and ticks the essays. If you set it to `true`, the site finds and ranks them first.

The cost: automatic finding needs the scope `https://www.googleapis.com/auth/drive.metadata.readonly`, which Google restricts. Until Google verifies your app:

- New visitors see an "unverified app" screen.
- The Google project stops at 100 new users. That count lasts for the project's lifetime, can't be reset, and Google sign-in stops when it runs out.

So use a **separate Google project** for it: repeat step 2 in a new project, also add the scope above, and use that project's three values. Your main project then stays unaffected.

## 4. Test before you share
- Sign in with your own account and pick two or three essays.
- Compare one doc with File, Version history in Google Docs.
- Try a friend's personal account, then a school account. Schools can block new apps.

## Don't change
Keep the `drive.file` scope. Unless you turn on automatic finding, add nothing else. Scopes that read a whole Drive are "restricted" by Google and need a review before the public can use them.
