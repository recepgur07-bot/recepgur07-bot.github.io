---
source: video-sistemi/docs/YOUTUBE-KANAL-MERKEZI-WEB.md
layout: default
lang: en
title: Channel Manager privacy notice
alt_url: /tr/kanal-merkezi/gizlilik/
description: How this utility handles authorized YouTube data.
---
# Channel Manager privacy notice

Maintained by Recep Gür. Contact: [recep@forali.app](mailto:recep@forali.app). Effective 24 December 2026. This notice concerns the desktop channel utility, not Forali's App Store apps.

## Data access and purpose
The utility uses YouTube API Services. Google's [Privacy Policy](https://policies.google.com/privacy) describes Google's own processing. The owner authorizes the YouTube account and channel through Google. The utility uses the permission to verify the channel ID and name; read video identifiers, titles, descriptions, language, visibility, processing and playlist information; and, on specific instruction, submit a private upload, translations or a comment. The underlying Google permission also permits modifying or deleting videos and comments, but the utility does not implement content deletion. It requests no Gmail or Drive access.

## Storage, use and disclosure
The utility keeps OAuth connection records in the owner's Mac Keychain. It sends credentials and the necessary request data to Google's OAuth and YouTube API endpoints. It does not save retrieved video metadata to a separate database, collect advertising data, sell Google user data, or use Google user data to train generalized AI models. It does not download videos from YouTube. Video files and publication materials selected by the owner are read from the Mac for authorized uploads.

Results can be displayed in terminal output or in the owner's private task history, and the owner may use an authorized assistant to operate the utility and receive the minimum relevant results. Such work is on the owner's behalf, not a public API service. The utility does not transmit credentials to assistants or other third parties; credentials are accessed locally by the utility. Any separate service used by the owner is subject to that service's privacy controls. Forali's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Revoking access and deleting data
The owner can revoke the utility's access at any time through [Google Account permissions](https://security.google.com/settings/security/permissions) or request disconnection from the local channel manager. The local disconnect action checks the named channel, revokes the token with Google and removes the local connection record. The owner can contact the address above to remove any remaining local authorized data or records following revocation, or to request deletion at any time. The operator will delete retained authorized data under its control promptly and within seven calendar days of a revocation or deletion request. The utility cannot delete data held by Google or other services, whose own privacy and deletion controls apply. There is no public service backend or tracking on this page.
