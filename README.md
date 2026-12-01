# QuantCircles website

A responsive, single-page static website for QuantCircles.

## Files
- `index.html` — complete website (HTML, CSS and JavaScript in one file).

## Publish with GitHub Pages
1. Create a GitHub repository named `QuantCircles-Website`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. GitHub will provide a `github.io` address when deployment completes.

## Connect quantcircles.com
1. In the repository, open **Settings → Pages → Custom domain**.
2. Enter `quantcircles.com` and Save.
3. In Spaceship DNS, add the DNS records currently specified in GitHub's official custom-domain documentation. For an apex domain, GitHub commonly uses four A records and an optional AAAA set; verify the current values in the documentation rather than relying on copied/stale values.
4. Also add a `www` CNAME pointing to your GitHub Pages hostname if you want `www.quantcircles.com`.
5. Wait for DNS propagation, then enable **Enforce HTTPS** in GitHub Pages.

Official guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## Before publishing
- Replace `research@quantcircles.com` with an email address you control, or remove the contact links until one is configured.
- Review all wording to ensure it accurately represents the current stage of the project.
- The chart and research index references are illustrative, not live data or validated index results.
- Check data, trademark, regulatory and employment/IP requirements before commercial use.
