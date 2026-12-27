# Admission Unwrapped

[Open the live site](https://admission-unwrapped.netlify.app/)

Turn Google Docs essays into a swipeable recap of writing activity, revisions, and feedback. Analysis runs in the browser. Google may omit older revisions, so the recap cannot capture every edit.

## Run locally

Run `python3 -m http.server 8000` from this folder. Open [localhost:8000](http://localhost:8000/) and choose **Play the sample**. No build or Google account is required for the sample.

## Deploy with Google Drive

1. Enable the Google Drive and Google Picker APIs. Configure OAuth with the site's homepage, privacy policy, and only the `drive.file` scope.
2. Register the exact site origin on a web OAuth client. Restrict the browser key to both APIs and allow the site plus `https://docs.google.com/*`.
3. In a deployment copy of `index.html`, fill in `CONFIG` with the client ID, restricted browser key, and project number. Keep credentials out of Git. Never include a client secret.
4. Publish only `index.html` and `privacy.html` on Netlify. Test the sample, the privacy link, and a Drive import with disposable documents.

The [privacy policy](privacy.html) explains which data the app reads.

## Copyright

© 2026 Yiguo Zhang. All rights reserved. See [LICENSE](LICENSE) for permitted use.
The setup notes above are for authorized maintainers.
