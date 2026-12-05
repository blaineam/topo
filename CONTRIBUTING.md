# Contributing

Thanks for wanting to help. Topo is a small web gallery of historical topographic maps.

## Ways to help

- **Found a bug or have an idea?** Open an issue and tell me what you saw, what you expected, and how to reproduce it. Screenshots are welcome.
- **Want to change something?** Small fixes can go straight to a pull request. For anything bigger, please open an issue first so we can agree on the direction before you spend your time.
- **Found a security problem?** Please don't file it publicly. See [SECURITY.md](SECURITY.md).

## Working on it

It is a static site: `index.html` loads the list of maps from `maps.json`, and the images live in `maps/large` and `maps/thumbs`. To preview, serve the folder and open it:

```sh
python3 -m http.server 8000
```

If you add a map, add its entry to `maps.json` with both a full-size image and a thumbnail, and make sure you have the right to share the scan. There are no automated tests, so check the gallery and lightbox in your browser.

## Pull requests

Keep each one focused on a single thing and say in the description what changed and how you checked it. Match the style of the code around your change.

## License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE). By submitting a contribution you agree that it is released under that same license. There is no separate agreement to sign.

## Be kind

Everyone here is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md). Thank you for being part of this.
