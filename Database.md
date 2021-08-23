# User: Utari利用者
- userId: ユーザーID （Twitter UserID）、識別用
- screenName: ユーザー名 （Twitter ScreenName）、セトリURLなどに使用
- displayName: ユーザー名 （Twitter DisplayName）、表示用
- visibility: ユーザー公開設定
- trustedRate: ユーザーの信頼値、楽曲データの編集権限などに利用
- repertory: [
  - songId: /Song/songId
  - comment: コメント
  - contentUrl: 歌ってみた動画など自作コンテンツのURL
]
- setori: [
  - setoriName: セトリ名
  - description: セトリの説明文
  - liveUrl: 放送URL
  - liveDate: 放送日（ソート用）
  - visibility: 公開設定
  - setoriSongs: [
    - songId: /Song/songId
    - index: 表示順（歌唱順）
  ]
]

# Song: 楽曲
- songId: 楽曲ID
- songName: 楽曲名
- artistName: アーティスト名
- description: 使用タイトル（CM/番組など）、権利者（作詞作曲編曲者など）の詳細
- since: リリース年
- songLinks: [ 
  - linkType: リンク種別（公式動画, 音源, 歌詞, カラオケ練習用動画, その他）
  - linkName: リンク表示名
  - description: リンク詳細
  - url: リンク先URL
]
- tags: [
  - songId: 楽曲ID
  - TagName: タグ名
]
- contents: [
  - owner: /User/userId
  - contentUrl: /User/repertory/contentUrl
]