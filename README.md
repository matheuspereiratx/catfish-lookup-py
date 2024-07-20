# Is that profile photo real?

![stack](https://img.shields.io/badge/stack-Python%20API%20client-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Someone new keeps dodging video calls. Before you get attached, see where their photos show up. This repo is a Python API client for people who suspect a dating profile is fake, with the face search widget on the page.

> Early. It does what is described here and little else.

## Setup

- `pip install -e .`
- Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from catfish_lookup_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Good to know

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

A profile photo turning up under another name is a warning sign, not a verdict.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Async client
- Result export to CSV
- Typed response models

## See also

For a managed version of this, see FaceOnLive's face search: https://faceonlive.com/face-search-online/

## License

MIT
