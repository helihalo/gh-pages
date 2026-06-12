# HeliHalo GitHub Pages

Static site for App Store Connect URLs.

## Deploy

1. Create a **public** repository: `helihalo/helihalo.github.io`
2. Copy everything from this folder into the repo root:

   ```
   index.html
   privacy/index.html
   ```

3. In GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)`

4. Wait 1–2 minutes. Site will be live at:

   | Page | URL |
   |------|-----|
   | Support / home | https://helihalo.github.io |
   | Privacy Policy | https://helihalo.github.io/privacy/ |

## App Store Connect

| Field | URL |
|-------|-----|
| **Privacy Policy URL** | `https://helihalo.github.io/privacy/` |
| **Support URL** | `https://helihalo.github.io` |
| **Marketing URL** | `https://helihalo.github.io` *(optional)* |
| **Contact email** | `drugbotana@gmail.com` |

## Notes

- Keep the app source code in a **private** repo — only this pages repo needs to be public.
- Update `privacy/index.html` if app permissions or data handling change.
