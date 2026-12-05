# ATC / Aviation VHF Feeder Guide

## Connect, verify and claim

1. Open [Feed Data](https://www.sannetwork.net/join?lang=en#data-feed) and choose the VHF / ATC card, or open [Stations](https://www.sannetwork.net/member?lang=en&service=vhf#stations) directly. Sign in to your SAN account.
2. Name the receiver, choose the applicable receiver or setup option, accept the Data Supply Declaration, and create the sending connection. Apply the generated setup on your receiver and keep your existing feed destinations. Create a separate connection for each receiver and data type.
3. After SAN accepts the first real upload for that connection, select **Claim this station**. Save the station country, coordinates, height above mean sea level, receiver and system. Repeat for each station you want to connect.
4. The Stations map opens at country scale and shows each claimed station as a red ring at its registered location. The map displays station centres, while aircraft, vessels and other observations are available in their respective views.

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
