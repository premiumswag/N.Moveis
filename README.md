# movei

Static N.Movies frontend for GitHub Pages.

## Configure the backend

Edit [config.js](config.js) and set `MOVIES_API_BASE_URL` to the deployed Render backend URL.

```js
window.MOVIES_API_BASE_URL = 'https://YOUR-BACKEND.onrender.com';
```

## GitHub Pages deployment

1. Create a GitHub repository named `movei`.
2. Push this folder as the repository root.
3. In GitHub: **Settings > Pages**.
4. Set **Source** to **Deploy from a branch**.
5. Select the branch and `/ (root)` folder.
6. Open `https://YOUR-USERNAME.github.io/movei/`.
