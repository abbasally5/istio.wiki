# Daily Release Information

> Daily releases aren't meant for general consumption

See https://github.com/istio-releases/pipeline/blob/master/README.md for more info about daily releases.

Daily releases are published to https://gcsweb.istio.io/gcs/istio-prerelease/daily-build/. These builds have passed release qualification tests.

All daily builds (including those that did not pass release qualifications tests) can be found at
https://gcsweb.istio.io/gcs/istio-release-pipeline-data/daily-build/.

Notes:
- The file name's timestamp is in UTC
- gcsweb also shows time in UTC

Installing the builds can be similar to installing the releases. E.g.

```
DAILY=0.7.0-pre20180325-09-15  # or whichever version you wish
curl -L https://git.io/getLatestIstio \
   | sed 's/github.com\/istio\/istio\/releases\/download/storage.googleapis.com\/istio-prerelease\/daily-build/'\
   | ISTIO_VERSION=$DAILY sh -
cd istio-$DAILY
```

## Troubleshooting

### No Daily Release Today
See https://github.com/istio-releases/pipeline/blob/master/README.md#monitoring