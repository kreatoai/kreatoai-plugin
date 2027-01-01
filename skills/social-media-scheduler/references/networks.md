# What each network accepts in Kreatoai

`requires` in `list_accounts` is the reference for what an account needs. Limits below apply to `content` and to each text in `options.captions`.

| Network (key) | Text | Media | Useful options |
|---|---|---|---|
| Instagram (`instagram`) | 2,200 characters | Image, video (Reel), or carousel of 2 to 20 images and videos. Images between 4:5 and 1.91:1 | `instagram.firstComment` (2,200), `instagram.trialReel` (`manual` or `auto`, single video) |
| Facebook Page (`facebook`) | 63,206 characters | Optional | `facebook.firstComment` (8,000) |
| TikTok (`tiktok`) | 2,200 characters | Required | `tiktok.postMode: "MEDIA_UPLOAD"` leaves a draft in the TikTok app |
| LinkedIn (`linkedin`) | 3,000 characters | Optional. Several images become a document carousel. A PDF goes out alone, on LinkedIn only | |
| YouTube (`youtube`) | 5,000 characters. The first line is the title | A video is required | `youtube.title` (100), `youtube.privacyStatus`, `youtube.madeForKids`, `youtube.tags`, `youtube.containsSyntheticMedia` |
| Threads (`threads`) | 500 characters, an emoji counts as 2 to 4. 5 links at most | Optional, carousel of up to 20 | `threads.topicTag` (50), `threads.firstComment` (500) |
| Pinterest (`pinterest`) | 800 characters | 1 to 5 images, or one video | `pinterest.title` (100), `link` in `pinterest`, `pinterest.boardIds` (ids in `list_accounts`; without them Kreatoai picks the board) |
| Bluesky (`bluesky`) | 300 characters | Optional: up to 4 images, or one MP4 video | |
| Google Business (`google_business`) | 1,500 characters | One photo at most, no video | `google_business.callToAction` (`type`, and `url` unless the type is `CALL`) |

## Stories

`options.format: "story"` publishes a Story on a Facebook Page or an Instagram account only: one image or one video of 60 seconds at most. The text is ignored.

## Choices that belong to the user

Ask, never guess: whether a YouTube video is made for kids, and whether a realistic video was made with AI.
