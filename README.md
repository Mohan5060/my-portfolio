# Mohanapriyan S - Portfolio Website

A responsive personal portfolio built with only HTML5 and CSS3 (no JavaScript, no frameworks).

## Files

```
portfolio/
├── index.html    (page content)
├── style.css     (design and layout)
└── README.md     (this file)
```

IMPORTANT: keep both files in the SAME folder, and keep the names exactly
`index.html` and `style.css` (all lowercase). Web servers are case-sensitive.

## Open it on your computer

Option 1 - quickest: double-click `index.html`.

Option 2 - VS Code with Live Server (auto-refresh while you edit):
1. VS Code: File > Open Folder > choose this `portfolio` folder.
2. Extensions (squares icon) > search "Live Server" (Ritwick Dey) > Install.
3. Right-click `index.html` > "Open with Live Server".
   (Do not press F5 / Run and Debug for a plain HTML site.)

## Add your details

Open `index.html` and search (Ctrl + F) for square brackets `[ ]` and `your-username`.

- [Degree and Department]        -> your degree and department
- [Project Repository URL]       -> replace href="#" with your repo link (4 places)
- your-username / [Your GitHub Profile URL] -> your GitHub link
- [Add one or two lines ...]     -> short description of the IoT and cloud projects
- [Technology 1], [Technology 2] -> tools used in those projects
- [Year]                         -> year you completed the NPTEL course
- Update CGPA, and delete the Phone <li> if you do not want it public.

Colors can be changed in the `:root` block at the top of `style.css`.

## Deploy for free (GitHub Pages)

1. Sign in at github.com > New repository.
   - Name it `your-username.github.io` to get https://your-username.github.io/
   - or any name (e.g. `portfolio`) to get https://your-username.github.io/portfolio/
   - Set it to Public.
2. In the new repo click "uploading an existing file", drag in `index.html`
   and `style.css` (the files themselves, not the folder), then Commit changes.
3. Settings > Pages > Source: "Deploy from a branch" > Branch: main, folder: / (root) > Save.
4. Wait 1-2 minutes and open your link.

To update later: open the file on GitHub > pencil icon, or upload the new file again.

## Deploy alternative (Netlify)

Go to app.netlify.com/drop and drag this whole folder onto the page.
