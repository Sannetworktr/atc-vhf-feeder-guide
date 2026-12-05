# ATC / Aviation VHF Feeder Guide

## Connect, verify and claim

1. Sign in, then open the [VHF setup guide](https://www.sannetwork.net/connect/vhf?lang=en). Choose your decoder or local source and name the station.
2. Create a sending connection for that receiver and data type. Apply the generated setup locally and start the sender. Keep existing keys, UUIDs and feed destinations.
3. In **Member → Stations**, verify an accepted upload from that connection. If **Check data flow** is available, use it to find the matching station.
4. Open the claim form, save the location and equipment, then confirm the station and its last-received time under **Stations**.

Keep your existing destinations and decoder configuration. Do not replace a global Ultrafeeder UUID. The setup does not enable redistribution of a third party's data.

### Send fresh MP3 segments

Download [san-feeder.py](https://www.sannetwork.net/san-feeder.py). Use `--once` for each fresh, authorized MP3 segment (1000–512000 bytes), rather than repeatedly uploading the same recording. This is not an Icecast relay or speech transcription service.

```sh
python3 san-feeder.py --service vhf --file segment.mp3 --once
```

The sending key is requested privately.

Contribute aviation voice audio that you are licensed or otherwise authorized to receive and redistribute.


## Send data

Endpoint `POST https://ingest.sannetwork.net/api/contribute/vhf`

Content type `audio/mpeg`

Supply the key through the `X-Ingest-Key` request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

Upload your own file after setting `SAN_INGEST_KEY` securely.

```bash
curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: audio/mpeg' \
  --data-binary '@segment.mp3' \
  'https://ingest.sannetwork.net/api/contribute/vhf'
```

## Verify and troubleshoot

Use the VHF-scoped key even though the site card says ATC. The server accepts audio segments and returns `acceptedBytes`. Keep the receiver in receive-only mode and obtain any required authorization before contributing ATC audio.

A successful response includes `ok: true` and `stationId`. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.


Updated 5 December 2026. Setup UI changes preserve existing ingest endpoints, validation, consent, ownership and feed destinations. Examples are documentation only; never upload synthetic observations to the public network.
