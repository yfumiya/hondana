# Hondana

背表紙で並べる読書記録アプリ（PWA）。本、メモ、写真はすべて端末の中（IndexedDB）に保存され、このリポジトリには入りません。

- 書誌: openBD（和書のISBN）、Open Library（洋書）、Google Books（任意。APIキーを端末に設定した場合）
- 表紙: 和書は国立国会図書館サーチ書影APIを直接表示。ほかはOpen Library、Google Books（CORS非対応の画像は images.weserv.nl 経由で端末に保存）

更新したら `sw.js` の `VERSION` を上げてください。
