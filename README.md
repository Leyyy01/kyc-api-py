# KYC Explainer: Python API client

A neutral explainer with demos of photo checks.

## Quick start

1. `pip install -e .`
2. Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from kyc_api_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## When the widget does not show up

- Open the browser console and look for blocked requests to faceseek.online.
- Check that your ad blocker or Content-Security-Policy is not removing the script.
- Make sure you replaced `YOURCODE`, and that the code only contains letters, digits, dash and underscore.
- Read the provider's terms and rate limits before you automate anything.

## The embed

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Elsewhere

A browser demo of face search from FaceOnLive: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

## License

MIT
