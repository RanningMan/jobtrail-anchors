# Jobtrail proof anchors

Public, append-only record of Jobtrail's daily proof anchors. Anyone can use it to check that a Jobtrail photo receipt hasn't been changed or backdated, without trusting Jobtrail's servers.

## What's here

| Path | Written by | Contents |
|---|---|---|
| `anchors/YYYY-MM-DD.json` | The daily anchor job (00:10 UTC) | The Merkle root over all receipts Jobtrail signed that day (UTC), the leaf count, the receipt log index range and the signing key ids. The same root is timestamped in Bitcoin through OpenTimestamps. |
| `keys.json` | The same job, whenever the keys change | Every public key Jobtrail has used to sign receipts: `{v, keys: [{key_id, alg, public_key, active_from, active_until}]}`. Old keys stay listed so old receipts keep verifying. |

The same files are served at `https://jobtrail.us/anchors/YYYY-MM-DD.json` and `https://jobtrail.us/.well-known/jobtrail-keys.json`. Because this repo's history is public and can't be quietly rewritten, it is an outside witness to those roots.

## Checking a photo

Open its verify page at `https://jobtrail.us/v/<code>`. The page runs the check in your browser and links back to the anchor for the photo's day. See [How verification works](https://jobtrail.us/how-verify).

Commits here are made automatically. Please don't edit or delete files by hand.
