# Topp Roots Lab website

The source for <https://topp-roots-lab.github.io>. The site is built with [Jekyll](https://jekyllrb.com) and
hosted on GitHub Pages: every commit to the `main` branch is rebuilt and published automatically within a
minute or two. Nothing needs to be installed to make routine updates — edit a file on github.com (pencil icon),
commit, done.

## Routine updates

Most content lives in plain-text lists in the `_data/` folder. Each file starts with a short note on its fields.

| To change…                         | Edit this file                                  |
| ---------------------------------- | ----------------------------------------------- |
| Add a news item                    | `_data/news.yml` (add a block at the top)       |
| Add a publication                  | `_data/publications.yml` (newest first)         |
| Add or update a lab member         | `_data/members.yml`                             |
| Move someone to former members     | cut from `_data/members.yml`, add to `_data/alumni.yml` |
| Add a tool or a dataset            | `_data/tools.yml`, `_data/datasets.yml`         |
| Update grants or research areas    | `_data/grants.yml`, `_data/research_areas.yml`  |
| Add an X-ray animation             | `_data/videos.yml`                              |
| Change the menu                    | `_data/navigation.yml`                          |
| Change contact details, site title | `_config.yml`                                   |

### Add a lab member

1. Put a square headshot (about 640 × 640 px) in `images/headshots/`, e.g. `jane-doe.png`. This is optional;
   people without a photo are shown with their initials.
2. Add a block to `_data/members.yml`:

   ```yaml
   - name: Jane Doe
     role: Postdoctoral Associate
     joined: 2026
     blurb: Root imaging and image analysis.
     photo: jane-doe.png
   ```

3. For a full profile page, copy `profile/_template.md` to `profile/jane-doe.md`, fill it in, and add
   `link: /profile/jane-doe.html` and `link_label: Bio` to the block above.

### The "Lab members over time" timeline

The Team page draws everyone as a bar on a year axis, built from the same two files:

- The PI (name and title passed from `lab.html`) comes first. Their bar starts at the earliest year of anyone
  in either file, so it moves back automatically if an earlier former member is added.
- Current members (`_data/members.yml`): the bar runs from `joined` to the present.
- Former members (`_data/alumni.yml`): the bar covers `years`, written as `2017–2020`, `2017-2020` or `'2018'`.

Current members come first, then former members. Within each group, whoever was in the lab most recently
comes first (latest end year), then the earliest start year, then the order of the file (`members.yml` is
also the order of the cards above). Current members all end "present", so they are ordered by `joined`. Anyone without a year is left off the timeline until one is filled in — for former
members that means they do not appear on the site at all. The axis starts at the earliest year in either
file and ends at the current year.

### Add a publication

Add a block to `_data/publications.yml`. Keep the list ordered newest first; the Papers page groups entries by `year`.

```yaml
- title: Title of the paper
  authors: Doe J, Topp CN
  year: 2026
  venue: Journal name
  url: https://doi.org/10.xxxx/xxxxx
  doi: 10.xxxx/xxxxx
  preprint: true        # only for pre-prints; leave the line out otherwise
```

### Add a news item

```yaml
- title: Jane presents at ASPB 2026!
  date: July 2026
  images:
    - file: jane-aspb-2026.jpg                          # file in images/
      alt: Jane Doe presenting a poster at ASPB 2026     # what the photo shows
```

YAML is fussy about indentation (use spaces, not tabs) and about colons: if a text value contains `: `,
wrap the whole value in double quotes.

## Pages

| Page            | File                | Notes                                          |
| --------------- | ------------------- | ---------------------------------------------- |
| Home            | `index.html`        |                                                |
| News            | `news.html`         | list comes from `_data/news.yml`               |
| Research        | `research.html`     |                                                |
| X-ray CT / XRM  | `XRT.html`, `XRM.html` | text is in the page, videos in `_data/videos.yml` |
| Papers          | `publications.html` | list comes from `_data/publications.yml`       |
| Tools, Data     | `tools.html`, `data.html` |                                          |
| Team            | `lab.html`          | lists and timeline (`_includes/lab-timeline.html`) come from `_data/` |
| Join            | `join.html`         |                                                |
| Profiles        | `profile/*.md`      | written in Markdown                            |

Shared pieces: `_layouts/` (page frames), `_includes/` (header, footer, cards), `assets/css/main.css`
(all styling — colours and fonts are variables at the top of the file), `assets/js/site.js`.

Dark mode: the switch in the header remembers each visitor's choice; until they use it, the site follows
their system setting. The dark colours are a second set of the same variables, under
`:root[data-theme="dark"]` at the top of `main.css`. When you add a colour, use a variable rather than a
fixed value, so it changes with the theme.

## Accessibility (required)

MSU requires every university website, lab sites included, to meet
[WCAG 2.2 AA](https://webaccess.msu.edu/policy/technical-guidelines). When you add content:

- **Images**: every meaningful image needs `alt` text saying what it shows (news photos: the `alt` field).
  Do not post screenshots of text (tables, flyers, social media posts) without putting the text itself
  in the alt text or on the page. Spec sheets and tables belong in an HTML table, as on the XRM page.
- **Videos**: give each one a different `title` and a `text` that describes what it shows. A video with
  sound or speech also needs captions (add them on Vimeo).
- **Links**: the link text should say where it goes ("Bio", "View on GitHub"), not "click here".
- **Headings**: in profile pages and Markdown, start with `##` and do not skip levels (`##` then `###`).
- **PDFs**: link to an accessible (tagged) PDF, or better, put the content on a page.

Problems can be reported through MSU's
[Report Inaccessible Digital Content form](https://go.msu.edu/digitalaccessibility) (linked in the footer).

## Preview the site on your computer (optional)

Needs Ruby 3.x.

```sh
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>. The page reloads as you edit.

## Credits

© Christopher Topp. Site maintained by the lab.
