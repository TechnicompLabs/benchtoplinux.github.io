# Benchtop Linux website

Static website for benchtoplinux.org. Open index.html to preview it locally. GitHub Pages can serve the repository root directly. The CNAME sets the custom domain and .nojekyll selects plain static hosting.

The distribution mark and the original light and dark desktop backgrounds come from [Technicomp Labs’ Benchtop branding package](https://github.com/TechnicompLabs/benchtop-branding) under CC BY-SA 4.0. Its license is in assets/COPYING.artwork.txt.

## Connect the folder to GitHub

From this folder, after copying in the website files, run the following commands to create a public repository in the TechnicompLabs organization. The GitHub CLI needs an account with permission to create organization repositories.

```sh
git init -b main
git add .
git commit -m "Add the Benchtop Linux website"
gh repo create TechnicompLabs/benchtoplinux.github.io --public --source=. --remote=origin --push
```

If the remote repository already exists and is empty, replace the final command with `git remote add origin git@github.com:TechnicompLabs/benchtoplinux.github.io.git` and `git push -u origin main`.

1. In the GitHub repository’s **Settings → Pages**, select **Deploy from a branch**, then **main** and **/ (root)**.
2. Confirm **benchtoplinux.org** in the repository’s custom domain field before pointing DNS at Pages.
3. At your DNS provider, point the apex to **technicomplabs.github.io** with an ALIAS or ANAME record if supported, or use GitHub’s documented Pages A records. For **www**, use a CNAME pointing to the organization’s default Pages hostname.
4. Enable **Enforce HTTPS** after GitHub provisions the certificate. Check both the home page and workstation.html under the custom domain.
5. In the Technicomp Labs repository, set `benchtop_site.live` to `true` after the new site is live.

[GitHub Pages custom domain and current DNS records](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

## Editorial follow-up

- Add an unscaled screenshot of a current Blueprint desktop. Record the image build and GNOME version, and use a clean user session with no personal information.
- Identify the installer image you recommend to first-time testers and its published checksum or signature. The site currently links to the build directory and the installer's documentation.
- Supply tested machine models and any model-specific limitations to extend the architecture-level hardware guide.
