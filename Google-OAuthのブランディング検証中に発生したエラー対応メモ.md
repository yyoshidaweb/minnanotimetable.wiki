これは、 [issue #274](https://github.com/yyoshidaweb/minnanotimetable/issues/274) 実施時のメモです。

## ■ 発生したエラー

```
ホームページの URL「https://minnanotimetable.com」のウェブサイトが登録されていません。
```

---

## ■ 原因

Google Cloud の
OAuthブランディング検証では、

**ドメインの所有権が確認されている必要がある。**

独自ドメインを追加したが、
Google Search Console で
所有権確認をしていなかったため検証失敗。

---

## ■ 解決手順

1. Google Search Console にアクセス
2. ドメインプロパティとして
   `minnanotimetable.com` を追加
3. DNSレコードによる所有権確認を実施
4. 所有権確認完了後、OAuth検証を再実行

→ 即座に検証成功

---

## ■ 学び

* OAuthの「承認済みドメイン登録」だけでは不十分
* Search Consoleでの所有権確認が必須
* 独自ドメイン切り替え時は必ず実施する