# User: Utari利用者
  - userId: ユーザーID （Twitter UserID）、識別用
  - screenName: ユーザー名 （Twitter ScreenName）、セトリURLなどに使用
  - displayName: ユーザー名 （Twitter DisplayName）、表示用
  - visibility: ユーザー公開設定
  - trustedRate: ユーザーの信頼値、楽曲データの編集権限などに利用

# Song: 楽曲
  - songId: 楽曲ID
  - songName: 楽曲名
  - artistName: アーティスト名
  - description: 使用タイトル（CM/番組など）、権利者（作詞作曲編曲者など）の詳細
  - since: リリース年

# SongLink: 楽曲に関するリンク
  - songLinkId: 楽曲リンクID
  - songId: 楽曲ID
  - linkType: リンク種別（公式動画, 音源, 歌詞, カラオケ練習用動画, その他）
  - linkName: リンク表示名
  - description: リンク詳細
  - url: リンク先URL

# SongTag: 楽曲タグ
  - songId: 楽曲ID
  - TagName: タグ名

# Repertory: ユーザー毎のレパートリー楽曲
  - userId: ユーザーID
  - songId: 楽曲ID
  - comment: コメント
  - link: 歌ってみた動画など自作コンテンツ

# Setori: ユーザー毎のセトリ（歌枠など用）
  - setoriId: セトリID
  - userId: ユーザーID
  - setoriName: セトリ名
  - description: セトリの説明文
  - liveUrl: 放送URL
  - liveDate: 放送日（ソート用）
  - visibility: 公開設定

# SetoriSong: セトリ毎の登録楽曲
  - setoriId: セトリID
  - songId: 楽曲ID
  - index: 表示順（歌唱順）