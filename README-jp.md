# docker-github-actions-runner

> **このファイルは正本（日本語版）です。**
> 英語版（参照）は [README.md](README.md) を参照してください。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/y-marui/docker-github-actions-runner/actions/workflows/ci.yml/badge.svg)](https://github.com/y-marui/docker-github-actions-runner/actions/workflows/ci.yml)
[![Charter Check](https://github.com/y-marui/docker-github-actions-runner/actions/workflows/dev-charter-check.yml/badge.svg)](https://github.com/y-marui/docker-github-actions-runner/actions/workflows/dev-charter-check.yml)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/y-marui?style=social)](https://github.com/sponsors/y-marui)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-donate-yellow.svg)](https://www.buymeacoffee.com/y.marui)

Linux の self-hosted GitHub Actions runner を Docker イメージとして提供し、runner をコンテナとして登録するスクリプトも含む。イメージは GHCR に linux/amd64 と linux/arm64(Raspberry Pi)で公開しており、新しいホストには Docker と `gh` があればよい(ローカルでビルドしない)。

~~~text
ghcr.io/y-marui/actions-runner:latest
~~~

イメージは Ubuntu 26.04 に runner、`git`、`gh`、`curl`、`jq`、`zip`、python(`pip`、`uv`)、node、`shellcheck`、`gitleaks`、`swiftlint`、Qt と headless Chromium のテストが読み込む共有ライブラリを加えたもの。秘密情報は含まず、登録トークンは実行時に渡す。Docker ソケットはマウントせず、runner ユーザーは sudo を使えない。`uv` のインタープリタは共有の `ar-cache` ボリューム(`UV_PYTHON_INSTALL_DIR=/runner/.cache/uv-python`)に置く。ジョブ内でイメージをビルドするための rootless `podman` を含む。
SwiftLintはUbuntu 26.04と異なるlibxml2 ABIを使うため、公式イメージのlibxml2とICUを同梱します。
CIでは書き出したイメージをrunnerユーザーで検証します。公開時は候補イメージを先にpushし、
amd64・arm64のネイティブ環境でSwiftLintと共有ライブラリを検証してから、
検証済みmanifestを`latest`とrunnerバージョンのタグへ昇格させます。


## Headless Chromium tests

Chromiumの共有ライブラリとLiberationフォントをイメージに事前導入し、ブラウザのジョブではsudoを使わない。ブラウザ本体とPlaywrightは含めない。プロジェクトのNode.jsとロック済み依存を準備してから、`npx playwright install chromium`でそのPlaywrightに対応するブラウザを取得し、テストする。小容量ホストに大きなブラウザを取得させない場合は、runnerのアーキテクチャラベルで対象を絞る。

コンテナを再作成するときは、これらのライブラリを含むイメージを使い、非rootのrunnerユーザーで実際のブラウザテストを確認する。古いコンテナ内に直接導入したパッケージは、再作成すると消える。

## Runners per OS

| OS | 方式 | 登録 |
|---|---|---|
| macOS | ネイティブ(LaunchDaemon) | dotfiles の `macos/setup_actions_runner.sh` |
| Windows | ネイティブ(Windows サービス) | dotfiles の `windows/setup_actions_runner.ps1` |
| Linux | Docker(リポジトリごとに 1 つ以上のコンテナ) | このリポジトリの `setup.sh` |

## Security: never register a runner on a public repository

self-hosted runner は、リポジトリのワークフローに書かれたコードをそのまま実行する。public リポジトリでは、fork からの PR が手元のマシンで任意のコードを実行できてしまう。`setup.sh install` は public リポジトリを拒否する。runner は、自分だけがワークフローを編集できる private リポジトリにだけ登録する。

## Setup: adding a host

必要なもの: Docker と、対象リポジトリの管理者権限で認証済みの `gh`。

~~~sh
git clone https://github.com/y-marui/docker-github-actions-runner
cd docker-github-actions-runner
bash setup.sh pull
bash setup.sh install OWNER/REPO...      # --dry-run で内容だけ確認できる
bash setup.sh status OWNER/REPO...
~~~

runner はリポジトリ単位で登録する(個人アカウントにはアカウント単位の runner がないため)。コンテナ名は `ar-<repo>`、登録状態は Docker volume `ar-<repo>` に保存する。volume に入るのは登録情報とジョブの作業領域だけで、runner 本体はイメージのものを共有する(1 ホストに 24 個立てても、本体 約450MB が 24 個にはならない)。pre-commit のキャッシュ（`~/.cache/pre-commit`）だけはコンテナごとの volume `ar-<repo>-pre-commit` にして、別 runner の同時ジョブが競合しないようにする（`~/.cache` のそれ以外は共有の `ar-cache`）。ワークフローは `runs-on: [self-hosted, linux-sh]` で選ぶ。

`setup.sh` の環境変数:

| 変数 | 既定値 | 意味 |
|---|---|---|
| `RUNNER_LABEL` | `linux-sh` | runner に付けるラベル |
| `RUNNER_HOST` | `hostname -s` | runner 名の接頭辞 |
| `RUNNER_IMAGE` | `ghcr.io/y-marui/actions-runner:latest` | 使用するイメージ |
| `RUNNER_CPUS` / `RUNNER_MEMORY` | 未設定 | コンテナごとの上限(例: `2` / `4g`) |
| `RUNNER_REPLICAS` | `1` | リポジトリごとのコンテナ数（下記） |
| `RUNNER_PODMAN` | `0` | `1` にすると、ジョブ内でイメージをビルドできる(下記)。ラベル `linux-podman` も付く |

### More than one runner per repository

runner は同時に 1 ジョブしか処理しないので、リポジトリの並列度は、全ホストに登録した runner の数で決まる。CI が少数の runner の後ろで待たされるリポジトリは、主ホストで `RUNNER_REPLICAS` を増やす。

~~~sh
RUNNER_REPLICAS=3 bash setup.sh install OWNER/REPO
~~~

1 つ目のコンテナは従来どおり `ar-<repo>`、2 つ目以降は `ar-<repo>-2`、`ar-<repo>-3`（runner 名も同じ接尾辞）で、volume は別々になる。`install` は既にあるコンテナをスキップするので、導入済みのリポジトリで数を増やすと、足りない分だけ追加される。`status` と `uninstall` は全レプリカが対象。`runner-ctl.sh`（[Idle stop and on-demand start](docs/runner-operations-jp.md#idle-stop-and-on-demand-start)）は、アイドルのコンテナを止め、ジョブが溜まったときに起動する。主ホストでは `ar-<repo>` を常時起動のままにして、追加レプリカだけを管理させることもできる。末尾が `-<数字>` のリポジトリ名（`foo` をレプリカ付きにすると `foo-2` と名前が衝突する）は避ける。

## Usage

runner を登録したら、workflow では `runs-on: [self-hosted, linux-sh]` で選択する
(`RUNNER_PODMAN=1` で導入した runner には `linux-podman` を加える)。ホスト上の runner は `setup.sh` で管理する。

~~~sh
bash setup.sh status OWNER/REPO...       # runner の状態
bash setup.sh pull                       # 最新のイメージを取得する("Updating the image on a host" を参照)
bash setup.sh uninstall OWNER/REPO       # "Removing a runner" を参照
~~~

## Building images in jobs (rootless podman)

イメージには rootless の `podman` が入っており、ジョブは Docker ソケットなしで `Dockerfile` を `podman build` し、結果を `podman run` できる。これにはユーザー名前空間とマウントが要り、Docker 既定の capability と seccomp・AppArmor のプロファイルが妨げるため、runner ごとに明示的に有効にする。

~~~sh
RUNNER_PODMAN=1 bash setup.sh install OWNER/REPO
~~~

このコンテナは `--device /dev/fuse`、`--cap-add SYS_ADMIN`、`seccomp=unconfined` / `apparmor=unconfined` で起動し(`--privileged` ではなく、ソケットなしは変わらない)、ラベル `linux-podman` が加わる。オプションなしで入れた runner は変わらない。ワークフローは `runs-on: [self-hosted, linux-sh, linux-podman]` で選ぶ。イメージの保存先はその runner 専用の volume で、レイヤーはジョブ間でキャッシュされる。

~~~sh
podman build -t app:ci .
podman run -d --name app app:ci
podman healthcheck run app   # Dockerfile の HEALTHCHECK と `podman build --format docker` が必要
~~~

## Updating the image on a host

~~~sh
bash setup.sh pull
docker stop -t 30 ar-<repo>
docker rm ar-<repo>
bash setup.sh install OWNER/REPO
~~~

`docker rm -f` は使わない。先に停止して、実行中のジョブを終わらせる。登録状態は volume にあるので、コンテナを作り直しても新しいトークンは要らない。
runner 本体の共有前に作った volume には本体の完全なコピーが残っている。新しいイメージで最初に起動したとき、そのコピーは削除され、登録情報は残る。
通常の停止（`docker stop`）では runner が自分でセッションを閉じるので、新しいコンテナは数秒でオンラインになる。クラッシュや強制終了の後は、GitHub 側で古いセッションが失効するまでの数分間、"A session for this runner already exists" と出続けることがあるが、自動で再接続する。

## Idle stop and on-demand start

任意。`runner-ctl.sh` が、アイドルの `ar-*` コンテナを止め、ジョブが溜まったときに起動する。常時稼働の主ホストのジョブを、小さな副ホスト（Raspberry Pi など）が取らないようにするための仕組み。主ホストでは `RUNNER_CTL_KEEP_PRIMARY=1` にして `ar-<repo>` を常時起動のままにし、追加レプリカだけを管理させる。`jq`・`curl` と、*Actions* の読み取り専用トークンが要り、systemd のユーザータイマーで動かす。方針（停止・起動・保活・優先順位）、手順、変数、遅延の調整は [docs/runner-operations-jp.md](docs/runner-operations-jp.md#idle-stop-and-on-demand-start) にある。

## Removing a runner

`bash setup.sh uninstall OWNER/REPO` で、全レプリカの GitHub 側の登録を解除し、コンテナと volume を削除する。追加レプリカだけを外す手順などは [docs/runner-operations-jp.md](docs/runner-operations-jp.md#removing-a-runner) を参照。

## Publishing

`.github/workflows/publish.yml` が、`main` の `Dockerfile` / `entrypoint.sh` の変更時と毎週、イメージをビルドして GHCR に push する(`latest` と runner のバージョン)。pull request では `ci.yml` がビルドできることだけを確認する。

最初の push ではパッケージが private で作られる。ホストが認証なしで pull できるよう、*Packages > actions-runner > Package settings* で一度 public にする。

## Versions

- `Dockerfile` の `RUNNER_VERSION` が runner のバージョンを固定する。runner は実行時に自己更新するので、古いままでも支障はない。ときどき上げる。自己更新の結果はコンテナの書き込み層に残る(1 コンテナあたり 約450MB)。新しいイメージでコンテナを作り直すと破棄される。
- Dependabot(`.github/dependabot.yml`)は、Docker のベースイメージと GitHub Actions を更新する。`SWIFTLINT_VERSION`、`GITLEAKS_VERSION`、`RUNNER_VERSION` は単なるビルド引数なので、手動で上げる。

## License

[MIT](LICENSE)

---
*この文書には英語版 [README.md](README.md) があります。編集時は同一コミットで更新してください。*
