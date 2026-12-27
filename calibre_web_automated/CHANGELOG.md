# Changelog

## 4.0.16

Still based on Calibre-Web Automated v4.0.8.

- Uploads through Home Assistant are streamed to the app instead of being
  held in memory by the Supervisor first, which refuses anything over 16 MB
- Uploading from Safari (iPhone, iPad, Mac) now ends on the task list
  instead of a page of raw JSON. Safari skips the upload progress bar and
  sends the form directly; CWA answered that with the reply meant for the
  progress bar (fix from CWA's main branch, not released yet)
- Uploaded files whose names are not in Latin script, or are very long, no
  longer get lost in ingest or fail with "File name too long" (fixes from
  CWA's main branch)
- Calibre 9.21 (was 9.1, as shipped by CWA v4.0.8)

## 4.0.15

Still based on Calibre-Web Automated v4.0.8.

- Faster start with a large library: ownership is only set on files and
  folders that are not `abc:abc` yet, instead of on every book and cover at
  every start (`chown -R`). The result is the same
- The image build installs the Ubuntu security updates published since the
  upstream image (among them ImageMagick and Ghostscript, which process every
  book and cover)

## 4.0.14

Still based on Calibre-Web Automated v4.0.8.

- CWA now listens on port 8084 and the app publishes it on 8084 (was
  8083). CWA puts its own port in the Kobo sync URL, so that URL only works
  when both are the same. Update the address on e-readers and OPDS apps to
  `http://<home-assistant>:8084`, and generate the Kobo sync URL again
- Sidebar entry renamed from "Books" to "Calibre"

## 4.0.13

Still based on Calibre-Web Automated v4.0.8.

- Run Calibre's post-install when the image is built instead of at every
  start, so the app no longer sets up Calibre again (up to several minutes)
  every time it starts

## 4.0.12

Still based on Calibre-Web Automated v4.0.8.

- Share the user of the automatic Ingress login (name and admin role, not
  the header) with the Shelfmark app, so it logs in as the same user

## 4.0.11

Still based on Calibre-Web Automated v4.0.8.

- Log in automatically as the CWA admin (or `ingress_user`) when the app is
  opened from Home Assistant, via Calibre-Web's reverse proxy login with a
  random header name per installation; the direct port 8083 still asks for a
  password. New options `ingress_auto_login` (default on) and `ingress_user`

## 4.0.10

Still based on Calibre-Web Automated v4.0.8.

- Share the library and ingest folder, and the Hardcover token, with the new
  Shelfmark app from this repository, via `.ha-share` in the app config
  folder (token file only readable by the app itself)

## 4.0.9

Still based on Calibre-Web Automated v4.0.8.

- Use Home Assistant's current app conventions: map type `app_config`
  instead of the legacy `addon_config` (same folder, still mounted at
  `/config`), no hardcoded `io.hass.*` image labels
- Documentation uses the new "apps" naming

## 4.0.8

- Initial release, based on Calibre-Web Automated v4.0.8
- Home Assistant Ingress via an nginx proxy that maps `X-Ingress-Path` to
  Calibre-Web's `X-Script-Name` subpath support
- Library and ingest folder configurable under `/share` or `/media`;
  settings and users in the app config folder, so all survive updates
- Options for Hardcover token, network share mode, ingest watch mode and
  extra environment variables
