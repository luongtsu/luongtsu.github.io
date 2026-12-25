# luongtsu.github.io
Chứa các file doc của các app (terms, privacy)

## Quy ước URL cho tất cả app (25/12/2026)

- Support URL dùng chung: https://luongtsu.github.io/support.html
- Marketing URL dùng chung: https://luongtsu.github.io/marketing.html
- Mỗi app có thư mục riêng chứa `index.html` (trang điều hướng, tùy chọn), `privacy.html`, `terms.html`, `thirdParty.html`, CSS và tài nguyên cần thiết. Chỉ các chính sách và thông báo bên thứ ba của app mới cần cập nhật riêng.
- ASC EN/VI và các locale khác dùng đúng hai URL root trên; không tạo thêm support.html hoặc marketing.html trong thư mục app. Privacy/Terms/Third Party dùng URL theo slug app, anchor ngôn ngữ nếu trang hỗ trợ.
- Marketing root giữ danh mục app; mục Upcoming không phải xác nhận đã phát hành. Chỉ sửa tên/trạng thái chính thức sau khi xác nhận phiên bản live. Gắn link legal theo app và giữ thông tin đúng với binary.

## Canonical links for upcoming app releases (2026-12-25)

Folder = repository slug without hyphens. All URLs below are relative to https://luongtsu.github.io; the two shared URLs above remain unchanged.

| App | Folder | Privacy | Terms | Third party | Status |
|---|---|---|---|---|---|
| TaskFocus | `taskfocus` | [Privacy](https://luongtsu.github.io/taskfocus/privacy.html) | [Terms](https://luongtsu.github.io/taskfocus/terms.html) | [Notices](https://luongtsu.github.io/taskfocus/thirdParty.html) | Existing policy; canonical copies and notices added |
| VocabMaster | `vocabmaster` | [Privacy](https://luongtsu.github.io/vocabmaster/privacy.html) | [Terms](https://luongtsu.github.io/vocabmaster/terms.html) | [Notices](https://luongtsu.github.io/vocabmaster/thirdParty.html) | New draft; verify account, advertising, voice and deletion |
| SpeakDaily | `speakdaily` | [Privacy](https://luongtsu.github.io/speakdaily/privacy.html) | [Terms](https://luongtsu.github.io/speakdaily/terms.html) | [Notices](https://luongtsu.github.io/speakdaily/thirdParty.html) | Existing pages; next release review |
| Rocket Mania | `rocketmania` | [Privacy](https://luongtsu.github.io/rocketmania/privacy.html) | [Terms](https://luongtsu.github.io/rocketmania/terms.html) | [Notices](https://luongtsu.github.io/rocketmania/thirdParty.html) | Existing policy; notices added |
| Atlas Tile Puzzle | `atlastilepuzzle` | [Privacy](https://luongtsu.github.io/atlastilepuzzle/privacy.html) | [Terms](https://luongtsu.github.io/atlastilepuzzle/terms.html) | [Notices](https://luongtsu.github.io/atlastilepuzzle/thirdParty.html) | Existing policy; canonical copies |
| Daily Routine | `dailyroutine` | [Privacy](https://luongtsu.github.io/dailyroutine/privacy.html) | [Terms](https://luongtsu.github.io/dailyroutine/terms.html) | [Notices](https://luongtsu.github.io/dailyroutine/thirdParty.html) | New draft; HOLD release |
| Routinery | `routinery` | [Privacy](https://luongtsu.github.io/routinery/privacy.html) | [Terms](https://luongtsu.github.io/routinery/terms.html) | [Notices](https://luongtsu.github.io/routinery/thirdParty.html) | New draft only; FREEZE, no app or ASC changes |
| Wildlife Jigsaw Studio | `wildlifejigsawstudio` | [Privacy](https://luongtsu.github.io/wildlifejigsawstudio/privacy.html) | [Terms](https://luongtsu.github.io/wildlifejigsawstudio/terms.html) | [Notices](https://luongtsu.github.io/wildlifejigsawstudio/thirdParty.html) | 2.0 policies finalized 25 December 2026 |
| Animal Discovery | `animaldiscovery` | [Privacy](https://luongtsu.github.io/animaldiscovery/privacy.html) | [Terms](https://luongtsu.github.io/animaldiscovery/terms.html) | [Notices](https://luongtsu.github.io/animaldiscovery/thirdParty.html) | Existing 2.0 candidate; release review |
| Love Mosaic | `lovemosaic` | [Privacy](https://luongtsu.github.io/lovemosaic/privacy.html) | [Terms](https://luongtsu.github.io/lovemosaic/terms.html) | [Notices](https://luongtsu.github.io/lovemosaic/thirdParty.html) | Existing 2.0 candidate; release review |
| Memorize | `memorize` | [Privacy](https://luongtsu.github.io/memorize/privacy.html) | [Terms](https://luongtsu.github.io/memorize/terms.html) | [Notices](https://luongtsu.github.io/memorize/thirdParty.html) | Legacy policy pointer only; source unavailable, not release-ready |

- Preserve `pomodoro/` and `tileatlas/` for installed versions and existing ASC links. New updates should use `taskfocus/` and `atlastilepuzzle/`. If the same release policy applies to both paths, keep them synchronized; otherwise retain version-specific text. Do not redirect/delete older policy URLs without checking installations.
- The new VocabMaster, Daily Routine and Routinery pages are local release drafts based on their current source, not verified live privacy statements. Confirm data flows, permission and SDK configuration, retention/deletion, consent, legal identity and license inventory against the final release. Routinery remains frozen; no app/ASC action.
- Memorize has no mapped source repo and its listing links a legacy Wix policy. Its new pages are navigation/reference placeholders only, not approved for ASC.
- For puzzle 2.0 updates, retain the old installed-version policy until the update is released; remove candidate warnings after owner review, verify purchases and privacy labels and reconcile with the actual binary.
- Release checklist: review policy & terms, ensure all notices/credits are complete, publish GitHub Pages and verify the URLs return HTTP 200, then update ASC privacy URL and in-app legal screens in the relevant next release. Do not replace live policies with drafts. Apple guidance: https://developer.apple.com/app-store/review/guidelines/#privacy.
