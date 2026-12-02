# Turkish Morphology Playground

Explore noun inflection with the original [Python suffix engine](https://github.com/ahmttyrlmz/turkish-suffix-engine) running in Pyodide. Select a root, suffix chain and proper noun option to see explanations.

## Run locally

```sh
python -m http.server 8000
```

Open http://localhost:8000.

## Deployment

In Settings → Pages select Deploy from a branch, main, / (root). Confirm the deployment succeeds before sharing the URL.

## Limitations

Requires internet access to load runtime and source; verb conjugation and full morphological parsing are not supported.

## Manual smoke check

Analyze `kitap` with plural and locative; expect `kitaplarda`.

## License

[MIT](LICENSE).
