
ATC / Aviation VHF Feeder Guide
Contribute aviation voice audio that you are licensed or otherwise authorized to receive and redistribute.

Set up your station
Use an authorized aviation-band AM receiver and audio capture chain. Encode the approved audio as short, self-contained MP3 segments. Confirm each segment plays locally before upload. The endpoint accepts individual files of 1,000 to 512,000 bytes.
Sign in to SAN Network and open the member API Center. Create a key scoped to vhf.
Send an initial batch of real observations using the endpoint below. Note the returned station ID and claim it in the member panel.
Check SAN Network coverage and stations. Refresh the page and select the matching feed.
Send data
Endpoint POST https://www.sannetwork.net/api/contribute/vhf

Content type audio/mpeg

Supply the key through the X-Ingest-Key request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

Upload your own file after setting SAN_INGEST_KEY securely.

curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: audio/mpeg' \
  --data-binary '@segment.mp3' \
  'https://www.sannetwork.net/api/contribute/vhf'
Verify and troubleshoot
Use the VHF-scoped key even though the site card says ATC. The server accepts audio segments and returns acceptedBytes. Keep the receiver in receive-only mode and obtain any required authorization before contributing ATC audio.

A successful response includes ok: true and stationId. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.





