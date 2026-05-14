# Lock In — Website

Static marketing + legal site for the [Lock In](https://lockinjournal.com) iOS app.
Hosted via GitHub Pages on the `main` branch, served at `lockinjournal.com`.

## Pages

- `/` — landing
- `/privacy.html` — Privacy Policy (App Store §5.1.2 requirement)
- `/terms.html` — Terms of Service
- `/support.html` — support contact + FAQ
- `/404.html` — fallback

## Edit and deploy

Just edit the HTML, commit, push to `main`. GitHub Pages rebuilds automatically.

```bash
git add .
git commit -m "Update privacy policy"
git push
```

## Custom domain (Njalla DNS)

DNS at Njalla must point to GitHub Pages:

```
A   @   185.199.108.153
A   @   185.199.109.153
A   @   185.199.110.153
A   @   185.199.111.153
```

The `CNAME` file in this repo binds the domain to the Pages site.
