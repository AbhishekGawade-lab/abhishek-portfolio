# Abhishek Gawade — Portfolio

A responsive React + Vite + Tailwind portfolio.

## Run locally
1. Install Node.js (LTS).
2. Extract this project and open the folder in VS Code.
3. Open the VS Code terminal and run:
   ```bash
   npm install
   npm run dev
   ```
4. Open the local URL printed by Vite (usually http://localhost:5173).

## Build
```bash
npm run build
npm run preview
```

## Deploy to Netlify (recommended)
1. Create a GitHub repository and push this project.
2. Sign in to Netlify and choose **Add new site → Import an existing project**.
3. Connect GitHub and select this repository.
4. Netlify should detect `netlify.toml`. Confirm:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Click **Deploy**. Netlify will provide a public `*.netlify.app` URL.

You can also use Netlify Drop: run `npm run build`, then drag the generated `dist` folder into Netlify's manual deploy area. Git-based deployment is better because future pushes deploy automatically.

## Contact form
The contact form uses Netlify Forms (`data-netlify="true"`). It works after deployment on Netlify. In the Netlify site dashboard, open **Forms** to view submissions and configure notifications. A local Vite preview will not submit to Netlify Forms.

## Update your details
Edit the `profile` and content arrays in `src/App.jsx`. Replace the resume PDF in `public/` with your latest resume, keeping the filename `Abhishek_Gawade_Resume.pdf` or update the download link in the hero section.

## Notes
- No GitHub profile or repository links have been invented. Add them when you have real public URLs.
- The project architecture visuals are illustrative summaries of the described systems, not screenshots of proprietary systems.
- Add project screenshots only when you have permission to publish them.
