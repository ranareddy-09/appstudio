# App Studio

Hosts the Privacy Policy and Support pages required by the App Store for my iPhone apps. They are served by GitHub Pages.

Site: https://ranareddy-09.github.io/appstudio/

## Apps

| App | Support URL | Privacy Policy URL |
|---|---|---|
| Converge | https://ranareddy-09.github.io/appstudio/converge/support.html | https://ranareddy-09.github.io/appstudio/converge/privacy.html |

## Folder layout

```
appstudio/
├── index.html          # Lists every app and links to its pages
├── README.md
└── <app-name>/         # One folder per app, lowercase
    ├── privacy.html    # Privacy Policy URL in App Store Connect
    └── support.html    # Support URL in App Store Connect
```

## Adding a new app

1. Copy `converge/` to a new folder named after the app, e.g. `cp -r converge myapp`.
2. In both pages, update the app name, description, FAQ, and the data the app collects, uses, and shares. The privacy policy must match the app's App Privacy answers in App Store Connect.
3. Replace `[DEVELOPER NAME]` and the contact email.
4. Add the app to the list in `index.html` and to the table above.
5. Commit and push. GitHub Pages republishes automatically, usually within a minute or two.

## Enabling GitHub Pages (one-time setup)

1. Open https://github.com/ranareddy-09/appstudio and go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
4. Wait for the deployment to finish. Progress is shown on the repo's **Actions** tab, and the site URL appears at the top of the Pages settings.
5. Open the URLs above in a browser to confirm they load. Then paste them into App Store Connect (**App Information → Privacy Policy URL** and **Version → Support URL**).

The repository must be **public** for GitHub Pages to work on a free GitHub plan.

## Before submitting an app

- No placeholders remain (`[DEVELOPER NAME]`, `YOUR-EMAIL@...`).
- Both pages load over HTTPS without signing in.
- The privacy policy matches the app's App Privacy answers and its permission messages (Info.plist usage descriptions).
