BEST TT MASONRY INC — ONE ZIP, SELF-CONTAINED WORKER

This package contains only two deployment files:
- worker.js: the complete website, with the official logo and all three project photos embedded directly inside it.
- wrangler.toml: Cloudflare Worker configuration.

There is NO public folder, NO assets folder, NO external image path, NO build step, and NO third-party font dependency. The images cannot go missing because they are embedded in worker.js.

Fresh deployment:
1. Extract this ZIP.
2. Put worker.js and wrangler.toml in the ROOT of a NEW GitHub repository.
3. Connect that repository to Cloudflare Workers Builds.
4. Set the deploy command to: npx wrangler deploy
5. Leave the build command blank.
6. Deploy.

If deploying from a local terminal instead, run `npx wrangler deploy` from the extracted folder.
Do not upload the ZIP itself into GitHub. Extract it first and commit the two files.
The site includes phone/address/hours, About Us, all seven services, and project photos. No non-working contact form or broken internal page buttons.
