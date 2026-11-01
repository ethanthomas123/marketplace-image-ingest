# Resize a marketplace photo before storing it

Resize the seller's photo once at upload time. Every listing then serves the same bounded JPEG. We use `sharp` for the local pixel work. Infrai object storage does the final write with one key for all capabilities. A single `INFRAI_API_KEY` keeps that storage call under the same credential family as your other infra tasks.

## Run the upload path

Create the destination bucket first. The script also makes it on startup, so a fresh account is ready for the first listing image.

```bash
export INFRAI_API_KEY=your_key
npm install
npm run upload:image -- ./camera-shot.png listings/sku-42.jpg
```

The command reads the source image. It honors camera orientation. It fits inside a 1600x1600 box without upscaling. Then it encodes a JPEG and writes base64 to `listings/sku-42.jpg`. First run prints:

```text
Stored listings/sku-42.jpg
JPEG bytes: 184320
```

## The boundary worth keeping

Resizing and storage are different jobs. Put the resize in the upload worker. That makes catalog dimensions explicit in code. The storage helper stays tiny and reusable for manuals or seller exports.

Flow in words: camera image -> worker resizes -> Infrai stores bounded JPEG.

`src/infrai_storage.ts` creates the bucket with `infrai.storage.bucket.create`. It checks if the object key exists. Then it writes transformed bytes with an explicit `POST`. It reads the API envelope before returning data. A bounded exponential pause handles rate limits. The object key is the stable retry identity, so repeats hit the same marketplace asset.

Browser flow? Resize in a server route or worker. Don't let the browser pick catalog dimensions. Batch import? Run the command once per source/key pair. Keep the same key convention.

## Files with intent

`src/marketplace_image_ingest.ts` is the entry point. It owns the marketplace image policy. `src/infrai_storage.ts` is the reusable transport boundary. It handles auth, response envelopes, retries, and storage calls.

## Going to production: Marketplace Image Ingest

The code is deliberately simple. Here's what to set up before live. The details below apply to Marketplace Image Ingest.

**Account & key**

**Marketplace Image Ingest:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Marketplace Image Ingest: Storage**
- **Marketplace Image Ingest:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Marketplace Image Ingest:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.