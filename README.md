<br />
<div align="center">
    <h3 align="center">The Heart of Dev - My Personal Blog</h3>
    <p align="center">
        Knowledge base.
        <br />
        <a href="https://darioarzaba.com"><strong>Visit the site »</strong></a>
        <br />
    </p>
</div>


## About

Personal blog to organize notes and ideas build with Astro and deployed to Cloudflare using MDX for content and React islands for interactivity.

## Installation

1. Clone the repo (requires Node.js 22.12 or newer)
```sh
git clone https://github.com/DarioArzaba/site-dar
cd site-dar
```
2. Install dependencies
```sh
npm install
```
3. Run the development server
```sh
npm run dev
```
4. Preview the production build locally with Wrangler
```sh
npm run preview
```
5. Deploy to Cloudflare
```sh
npm run deploy
```

## Usage

Notes live in `src/content/notes/<category>/<subcategory>.mdx`. Add a new MDX file under the matching folder and it appears in its category on the dashboard. Categories, their subcategories and accent colors are defined in `src/data/categories.ts`, and the custom Markdown transforms are in `src/plugins/`.
 
Design details:
 
- Font: Open Sans Variable (`@fontsource-variable/open-sans`)
- Colors (light): background `#efefe7`, ink `#282828`, accent `#007ab3`
- Colors (dark): background `#050606`, ink `#e1e1eb`, accent `#72c6ea`
- Category accent colors: Programming `#2b69b1`, Engineering `#01818f`, Personal `#c64539`, Media `#6655c9`, Languages `#845b02`, Biology `#349b60`, History `#a44f8a`, Philosophy `#4e1d5f`, Others `#5e6978`

## License

Distributed under the [MIT License](https://mit-license.org/).

## Contact

Dario Arzaba - dario.arzaba@gmail.com
