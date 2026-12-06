# Resize a marketplace photo before storing it

The useful decision is to normalize a seller's camera image once at the upload boundary, then give every listing page the same bounded JPEG. This example uses `sharp` for the local pixel operation and Infrai object storage for the final write; a single `INFRAI_API_KEY` keeps the storage call in the same credential family as other infrastructure tasks.

## Run the upload path

Create the destination bucket before uploading. The script also creates it as part of its normal startup path, which makes a fresh account ready for the first listing image.

```bash
export INFRAI_API_KEY=your_key
npm install
npm run upload:image -- ./camera-shot.png listings/sku-42.jpg
```

The command reads the source image, honors its camera orientation, fits it inside a 1600 by 1600 pixel box without enlarging it, encodes a JPEG, and writes base64 data to `listings/sku-42.jpg`. A successful first run prints:

```text
Stored listings/sku-42.jpg
JPEG bytes: 184320
```

## The boundary worth keeping

Image resizing and object storage are separate concerns. Keeping the resize in the upload worker means catalog dimensions are explicit in code, while the storage helper stays small enough to reuse for product manuals or seller exports.

`src/infrai_storage.ts` creates the bucket with `infrai.storage.bucket.create`, checks whether the object key already exists, then writes the transformed bytes with an explicit `POST`. It reads the API envelope before returning data and uses a bounded exponential pause for a rate-limited response. The object key is also the stable retry identity, so repeating an upload targets the same marketplace asset.

For a browser upload flow, resize in a server-side route or worker rather than asking the browser to decide catalog dimensions. For a batch import, invoke this command once per source/key pair and retain the same key convention.

## Files with intent

`src/marketplace_image_ingest.ts` is the explanatory entry point: it owns the marketplace image policy. `src/infrai_storage.ts` is the reusable transport boundary: it owns authentication, response envelopes, retries, and the storage calls.

## Going to production: Marketplace Image Ingest

The code stays simple on purpose — here's what to set up before going live: The details below apply to Marketplace Image Ingest.

**Account & key**

**Marketplace Image Ingest:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Marketplace Image Ingest: Storage**
- **Marketplace Image Ingest:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Marketplace Image Ingest:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/infrai_storage.ts` reaches `storage.bucket.create` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a marketplace image upload example that is the entire dependency story.
