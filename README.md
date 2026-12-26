# kristenmedwards.github.io

The personal website of Kristen M. Edwards. GitHub Pages builds it with Jekyll each time a change reaches the `main` branch. There is nothing to install and no build step to run.

## Where things are

| To change | Edit |
| --- | --- |
| Publications | `_data/publications.yml` |
| Talks, panels, teaching | `_data/talks.yml` |
| Press and interviews | `_data/press.yml` |
| Fellowships and awards | `_data/recognition.yml` |
| Research projects and figures | `_data/projects.yml` |
| Education and experience | `_data/about.yml` |
| Volunteering and service | `_data/outreach.yml` |
| Email, profile links, CV link | `_config.yml` |
| Home biography | `index.html` |
| Full biography | `about.html` |
| Industry & Advisory text | `industry.html` |
| Congressional testimony feature | `_includes/testimony.html` |
| Menu | `_data/navigation.yml` |
| Colors, type, spacing | `assets/css/site.css` (the values at the top) |

Each data file starts with a short note on its fields.

## Add a publication, talk or press item

1. On GitHub, open the data file and press the pencil icon.
2. Copy an existing block, paste it above the older entries and change the text. Keep the indentation as it is.
3. Put text in double quotes when it contains a colon, a quotation mark or `&`.
4. Commit. The site updates in about a minute.

If an update does not appear, open the repository's **Actions** tab. A failed build is almost always a missing quote or a changed indent, and the message names the file and line.

- **Your name** is emphasised in author lists automatically. Write authors as published, with `*` after equal contributors.
- **Upcoming talks:** add `upcoming: true`. Delete that line after the event.
- **Teaching:** use `kind: teaching`. The Teaching heading appears with the first entry.
- **Home page:** it always shows the five newest talks and panels, and the three projects marked `featured: true`.

## Add a photo

1. Resize it to about 1600 pixels wide and save it as a JPEG under 400 KB.
2. Put it in `assets/img/photos/`.
3. Add a line like this to a page, with the real width and height:

   ```
   {% include photo.html file="name.jpg" w=1600 h=1067 alt="What the photo shows" caption="Event, place, date" %}
   ```

Photos turn black and white on the page, so keep the originals in color. To show one in color, add `color=true` to that line. Research figures go in `assets/img/figures/` and stay in color.

## Add a CV

Save the PDF as `assets/cv.pdf` and set `cv: /assets/cv.pdf` in `_config.yml`. A CV link then appears on the home page, the contact page and the footer.

## When the degree is conferred

Update the sentence about February 2027 in `index.html` and `about.html`, and the first education entry in `_data/about.yml`.

## Preview on your computer (optional)

With Ruby installed, run `gem install github-pages webrick`, then `jekyll serve` in this folder, and open http://localhost:4000.

## Fonts

Newsreader and Courier Prime are served from `assets/fonts/`. Both are under the SIL Open Font License.

The `images/` folder holds files from the previous version of the site, kept so that old links to them still work.
