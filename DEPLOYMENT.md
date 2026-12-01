# Curry N Jerk: GitHub Pages stakeholder preview

Use this guide to publish and update the temporary website preview outside ChatGPT. Repository setup was completed on December 1, 2026 with GitHub Pages serving main → /docs. The Actions tab records the status of each deployment.

## Preview details

- **Repository:** [currynjerk/currynjerkwebsite.github.io](https://github.com/currynjerk/currynjerkwebsite.github.io)
- **Preview address:** [https://currynjerk.github.io/currynjerkwebsite.github.io/](https://currynjerk.github.io/currynjerkwebsite.github.io/)
- **Publishing branch:** `main`
- **Publishing folder:** `/docs`
- **Purpose:** temporary stakeholder review while the restaurant website is being finished.

The preview is public: anyone with the link can open it without ChatGPT or a GitHub sign-in. Its pages should carry a `noindex` instruction asking search engines not to list them. **Noindex is not password protection.**

The preview uses the GitHub address above. Leave the GitHub Pages custom-domain field empty and leave `currynjerk.com` and its DNS settings unchanged.

## 1. Publish the latest website files

1. Generate a fresh static export of the latest approved website. GitHub Pages needs the finished HTML, CSS, JavaScript, images, and other public files.
2. Place the **contents** of that export inside the repository's `docs` folder. The homepage must be `docs/index.html`, rather than another website folder inside `docs`.
3. Include every exported page and asset. Keep the preview's `noindex` instructions. Do not add a custom-domain `CNAME` file.
4. Check that links, images, scripts, and navigation work under the project address `/currynjerkwebsite.github.io/`, including when a visitor opens an interior page directly.
5. Commit the updated `docs` folder to `main` with a clear message, such as “Update stakeholder website preview.”

## 2. Enable GitHub Pages

1. Open the [repository](https://github.com/currynjerk/currynjerkwebsite.github.io).
2. Select **Settings**, then **Pages** in the sidebar. You can also open [Pages settings directly](https://github.com/currynjerk/currynjerkwebsite.github.io/settings/pages).
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to **main**.
5. Set the folder to **/docs**.
6. Select **Save**.
7. Leave **Custom domain** empty.

This setup does not require a custom GitHub Actions workflow file. GitHub's official instructions describe selecting an existing branch and either its root or `/docs` folder. [Official publishing-source instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 3. Wait for publication

1. Open the repository's [Actions tab](https://github.com/currynjerk/currynjerkwebsite.github.io/actions).
2. Look for the automatic Pages build and deployment associated with the new commit. GitHub uses an internal Actions workflow even when **Deploy from a branch** is selected.
3. Open that run and wait for the build and deployment to succeed.
4. Return to **Settings → Pages**. Once GitHub reports the site is published, use its **Visit site** link.

If a run fails, open the failed step to read its message before retrying. Check that `docs/index.html` exists on `main` and that Pages still points to `main` and `/docs`. [Official Pages build troubleshooting](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#troubleshooting-publishing-from-a-branch)

## 4. Check the published preview before sharing

Use the expected [preview address](https://currynjerk.github.io/currynjerkwebsite.github.io/) and confirm:

- The homepage opens, with its images, colors, fonts, and navigation.
- The restaurant is described as Panamanian.
- The menu, dish pages, Specials & Rewards, catering, contact, and visit pages open directly and through the navigation.
- Birthday dining says **six people total: the birthday guest plus at least five others**.
- The take-home special and rewards benefits match the approved information.
- Online ordering, birthday requests, rewards signup, phone, email, and directions lead to the intended destinations.
- Forms and any confirmation messages behave as intended. Confirm receipt separately when performing an authorized form-delivery test.
- The mobile layout works and no essential content is cut off.
- Preview pages retain their `noindex` instruction.
- `currynjerk.com` has not been connected or redirected to this preview.

After these checks pass, share the verified preview link with stakeholders. The link opens the website directly outside ChatGPT.

## 5. Publish later revisions

1. Make the website changes in its source project and generate a **new static export**.
2. Refresh the contents of `docs` from that export, including changed assets and interior pages. Remove outdated exported files that are no longer part of the site.
3. Keep `docs/index.html` at the top of the publishing folder, preserve working project-path links, and retain the preview's `noindex` instructions.
4. Commit the refreshed `docs` folder to `main`.
5. Watch the new automatic Pages build in **Actions** until it succeeds.
6. Reload the preview and verify the changed pages before sharing the revision.

The Pages settings stay at **Deploy from a branch → main → /docs** for these updates. Moving to the restaurant's final domain is a separate launch step.
