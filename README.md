# Count me in · UX case study website

Static site, no build step. Every case study page from Figma is in `img/`, in order.

## Deploy on Vercel
Option A (GitHub): put this folder's contents in a GitHub repo, then on vercel.com choose Add New > Project, import the repo, keep Framework preset "Other", no build command, and click Deploy.
Option B (CLI): in this folder run `npx vercel` and then `npx vercel --prod`.

After the first deploy, change `og:image` in index.html to the full URL (for example https://your-site.vercel.app/og.jpg) so link previews show the cover.
