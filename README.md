# tera-download

download files from TeraBox directly in the browser without using the official app.

![demo](demo/demo.gif)

## Usage

### Download a Single File

1. Open a TeraBox share page
2. Select a file
3. Click the normal download button
4. The script intercepts the request and starts the direct download

### Download Multiple Files

1. Select multiple files
2. Click the download button

Or use the userscript menu:

- Individual file names
- `download all`

## Notes

- You must be logged into TeraBox for downloads to work
- Folder downloads are not supported directly
  - Open the folder first to retrieve file links
- Some browsers block automatic multiple downloads by default
  - Allow multiple downloads for the site if prompted
