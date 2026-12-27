# Rattle scutes

Six packages for [Rattle](https://rattle.fast), with their specs and proofs. They do no IO: they build and read the bytes, and
curl or your program sends them. All are unofficial, and none is from the services they talk to.

| Package | What it does |
|---|---|
| `aws_sigv4` | Signs AWS requests with Signature Version 4 |
| `s3_requests` | Signed requests to read, write, list and delete objects in S3 and stores with its API |
| `curl_config` | Writes an HTTP request as a config for `curl --config -` |
| `openai_chat` | Requests for the OpenAI chat API and those like it |
| `cloudflare_api` | Requests for Cloudflare's zones, DNS records, cache and Workers KV |
| `sse_events` | Reads server-sent events as they arrive |

They are in the [den](https://den.rattle.fast). To add one to a project: `rat add s3_requests`.

The top of each `src/lib.rt` says what is proved and what isn't. `openai_chat`, `cloudflare_api` and `s3_requests` haven't been
tried against the real services yet.

To check everything: `rat prove` and `rat test --prove`.

Apache-2.0
