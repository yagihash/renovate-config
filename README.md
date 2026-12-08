# renovate-config

yagihash のリポジトリで共通の [Renovate](https://docs.renovatebot.com/) 設定（shareable config preset）。

## 使い方

各リポジトリの `renovate.json` で、この preset を `extends` に指定する。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>yagihash/renovate-config"]
}
```

リポジトリ固有の設定（言語ごとのパッケージのグルーピング、`ignorePaths` など）は、各リポジトリの `renovate.json` に追加で書く。

