Convert to avif: `ffmpeg -i FILE -c:v libsvtav1 -preset 0 -svtav1-params tune=0:scenecut=0:avif=1 -frames:v 1 -vf "scale=w=1280:h=720:force_original_aspect_ratio=increase,crop=1280:720" out.avif`
GitHub Social preview (1280x640, content inside the 1120x480 safe area of the Open Graph template): `ffmpeg -i FILE -filter_complex "[0:v]split=2[bg][fg];[bg]scale=1280:640:force_original_aspect_ratio=increase,crop=1280:640,boxblur=30:5,eq=brightness=-0.15[bg];[fg]scale=1120:480:force_original_aspect_ratio=decrease:force_divisible_by=2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2,format=rgb24" -frames:v 1 out.png`
https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=jx3SD2Ww9Ck&format=json

# Astro Starter Kit: Minimal

```sh
pnpm create astro@latest -- --template minimal
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `pnpm install`             | Installs dependencies                            |
| `pnpm dev`             | Starts local dev server at `localhost:4321`      |
| `pnpm build`           | Build your production site to `./dist/`          |
| `pnpm preview`         | Preview your build locally, before deploying     |
| `pnpm astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `pnpm astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
