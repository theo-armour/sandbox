# GubGub

Build single HTML file that, given a GitHub username, displays the user's profile information and all repositories, along with the folders and files in each repository and the content of each file.

Any discussion on this?

## Use

Open [index.html](index.html), type a GitHub user or organization name, and press Enter.

- Left column: a repositories panel above a folders-and-files panel, each scrolling on its own; file content on the right
- Shows Markdown, plain text and images; other files link out to GitHub
- HTML files run as working pages in a sandboxed frame ("show source" switches to the code), and PDFs show in a frame. Both load through the jsDelivr CDN, which can lag a recent push by some hours
- Python notebooks (`.ipynb`) show through nbviewer.org in a frame, with an "open in Colab" link to run them
- Public repos only. GitHub allows 60 API calls an hour; each user costs 2+ calls and each repo 1, and file content costs none
- Optional access token (🔑 Token) raises the limit to 5,000 calls an hour. It is saved in this browser's localStorage and sent only to api.github.com
- Links are shareable: `index.html#user/repo/path/to/file`

## Changelog

### 2026-12-01

- Renamed from User Viewer to GubGub
- Repos and folders share one column, as two stacked panels that scroll separately, with a draggable divider between them
- Python notebooks show through nbviewer, with an "open in Colab" link
- HTML files and PDFs show in a frame
- Draggable divider between the two columns
- Slimmer header: one row, with the profile pinned at the top of the left column
- Optional access token, and a count of API calls left, at the bottom of the left column
- Remembers the users and orgs you picked, as a dropdown list on the name box
- Clicking a repo name opens it; clicking it again closes it
- Folder renamed from `user-viewer` to `gubgub`
- Clicking the title reloads the page
- First version

