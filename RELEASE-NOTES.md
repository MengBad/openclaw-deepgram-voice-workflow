# Release and Publish Notes

## Current public release

- GitHub repo: `MengBad/openclaw-deepgram-voice-workflow`
- GitHub release: `v0.1.0`
- ClawHub slug: `deepgram-voice-workflow`

## Publish gotcha discovered during first release

The current public `clawhub` CLI (`0.7.0`) does not send `acceptLicenseTerms` in the publish payload.

ClawHub server-side publish currently requires:

```json
{
  "acceptLicenseTerms": true
}
```

Without that field, publish fails.

## Practical workaround used

For the first release, publish was completed by sending the multipart request manually with:

- skill files
- normal publish payload fields
- `acceptLicenseTerms: true`

## Recommended follow-up

- Check whether newer `clawhub` CLI releases add native support for this field
- If not, keep a small helper script for manual publish until upstream CLI catches up
