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

リポジトリ固有の設定（`ignorePaths`、そのリポジトリだけのグルーピングや `rangeStrategy` など）は、各リポジトリの `renovate.json` に追加で書く。

## この preset が決めていること

### 更新を待つ期間

公開から 7 日経ったリリースだけを提案する（`minimumReleaseAge`）。待っている更新は PR にならず、Dependency Dashboard に出る。次のものは待たない。

- yagihash 配下の依存（自分のアクション・ツール・モジュール・イメージ）
- 脆弱性の修正
- リリース日時が取れないもの（ghcr.io や gcr.io など Docker Hub 以外のイメージと、Dart SDK）。日時がないと経過日数を判定できず、待たせると提案されないままになる

### 自動マージ

ブランチ上のチェックがすべて通った更新は、自動でマージする。次のものは自動でマージしないので、レビューしてマージする。脆弱性の修正も同じ基準で扱う。

- major 更新
- npm・crates.io・pub.dev のパッケージの、0.x の minor 更新（0.x の minor は破壊的変更を含みうる）

マージは GitHub の auto-merge ではなく、Renovate 自身が実行のたびに行う（`platformAutomerge: false`）。GitHub の auto-merge は必須チェックしか見ないので、Renovate が待機中と報告している PR（`renovate/stability-days` が pending）もマージしてしまう。

Renovate がマージするのは、ブランチが main に追従していて、必須でないものも含めてチェックがすべて通っている PR だけ。そのため、マージまでに時間がかかる。

- PR を作った実行ではマージしない。早くても次の実行になる。
- 1 回の実行でマージするのは、リポジトリごとにほぼ 1 件。マージで main が進むと、残りの PR は rebase されて CI をやり直し、次の実行を待つ。

### バージョンの固定

範囲で書かれたバージョンは固定する（`rangeStrategy: pin`）。GitHub Actions は commit SHA に、ワークフローのコンテナイメージは digest に固定する。次のものは固定しない。

- `go.mod` の `go` 行。そのモジュールが要求する最低バージョンなので、書かれたままにする。Renovate に上げさせたいリポジトリは、`rangeStrategy: bump` を指定する
- `package.json` の `engines` / `devEngines` / `peerDependencies`

### lock file maintenance

npm / pnpm / Yarn と Cargo だけ、毎週月曜（JST）に行う。これらは lock file を作り直すときに、パッケージマネージャー自身が「公開から 7 日」を守る（`minimumReleaseAgePackageManagerSync`）。パッケージマネージャーが古いなどで Renovate がそれを確認できないときは、PR の `renovate/stability-days` が pending のままになり、自動ではマージされない。

### スクリプトやワークフローに書いたバージョン

ワークフロー（`.github/workflows/*.yml`）、`action.yml`、`scripts/` 配下のシェルスクリプトでは、バージョンのすぐ上の行にコメントを書くと、Renovate が更新する。

```yaml
- run: |
    # renovate: datasource=github-releases depName=suzuki-shunsuke/ghalint
    version=v1.6.0
- uses: example/setup-tool@0123456789abcdef0123456789abcdef01234567 # v1.0.0
  with:
    # renovate: datasource=npm depName=pnpm
    version: "10.20.0"
```

- コメントは `# renovate: datasource=<datasource> depName=<name>` で始める。続けて `packageName=...`、`versioning=...`、`extractVersion=...` を、この順で書ける。
- 次の行は、`name=値`（シェル変数。`export` / `readonly` / `local` を付けてもよい）か `name: 値`（YAML のキー）にする。値は引用符で囲んでもよい。
- コメントは独立した行に書く。行末に書いたコメントと、値との間に空行があるコメントは読まれない。

## preset を変更するとき

- CI の `validate-config` が、`renovate-config-validator` で `default.json` と `renovate.json` を検査する。検査するのはオプションの名前と値（正規表現を含む）で、設定が意図どおりに効くかまでは確かめない。
- `lockFileMaintenance` は、packageRules では有効にできない。Renovate は、packageRules を適用する前に lock file maintenance を行うかを決める。トップレベルか、マネージャーごとの設定（`npm` / `cargo`）に書く。
- `vulnerabilityAlerts` に書いた設定は、packageRules より優先して適用される。ここに `automerge: true` を書くと、「major は自動マージしない」などの rule を上書きする。
