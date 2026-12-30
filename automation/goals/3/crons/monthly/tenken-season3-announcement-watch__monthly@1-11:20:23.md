---
id: tenken-season3-announcement-watch
title: 転剣3期 放送時期チェック
enabled: true
owner: goal:3
mode: task
schedule:
  kind: monthly
  timezone: Asia/Tokyo
  time: 11:20:23
  dom: [1]
delivery:
  - chat_id: 842a3c0f-029a-4222-8bfa-13ed77d62319
metadata:
  tags: [cron:timing-window-start:10:00:00, cron:timing-window:7200s]
  originating_chat_context_json: '{"chat_id":"842a3c0f-029a-4222-8bfa-13ed77d62319","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"0ee14ad0-9b33-44b5-9306-1bf47ca4640d"}'
  presentation_locale: ja-JP
---
『転生したら剣でした』第3期（転生したら剣でしたIII）の放送時期が公式発表されていないか確認する。

背景:
- ユーザー（トレーナー）は第3期の放送を楽しみにしており、放送時期が発表されたら知らせるよう依頼した。
- 2026年12月24日に第3期制作決定が発表されたが、その時点では放送時期は未発表だった。
- 追跡項目: goal_8b296d975f20（転生したら剣でした第3期の放送時期発表）

手順:
1. 公式サイト、公式X、出版社（マイクロマガジン社）の発表を優先して検索し、放送開始年月・時期が公式に発表されているか確認する。予想記事や非公式情報は発表として扱わない。
2. 放送時期が公式発表されていた場合: 放送開始時期、放送局・配信先（発表されていれば）、出典URLをユーザーに知らせる。その後、この定期チェック（cron id: tenken-season3-announcement-watch）を削除し、追跡項目 goal_8b296d975f20 を完了にする。
3. まだ未発表の場合: ユーザーには何も知らせず、静かに終了する。追跡項目への活動記録は不要。
4. 検索で確認できなかった場合も、推測で知らせない。
