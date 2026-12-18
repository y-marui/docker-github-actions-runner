---
description: "runner コンテナの運用手順: runner-ctl.sh によるアイドル停止とオンデマンド起動（変数・systemd タイマー・遅延の調整）と runner の削除（日本語の正本）"
read_when: "runner-ctl.sh を設定・調整するとき、または runner や追加レプリカを削除するとき"
---

# runner の運用

> **このファイルは正本（日本語版）です。**
> 英語版（参照）は [runner-operations.md](runner-operations.md) を参照してください。

[README-jp.md](../README-jp.md) の一部。

## Idle stop and on-demand start

任意。常時稼働の主ホストと、小さな副ホスト（Raspberry Pi など）が同じリポジトリを登録していると、GitHub は同じラベルの空いている runner のどれかにジョブを渡す。そのため副ホストにもジョブがランダムに流れ、どのコンテナもリスナーを常時動かしてしまう。`runner-ctl.sh` は副ホストを静かに保つ。主ホストでは `RUNNER_CTL_KEEP_PRIMARY=1` にする。各リポジトリの 1 つ目（`ar-<repo>`）は常時起動のままで、追加レプリカ（`RUNNER_REPLICAS` による `ar-<repo>-2` 以降）だけを、アイドルで止め、ジョブが溜まったときに起動する。

- **停止**: `RUNNER_CTL_IDLE_MINUTES` の間ジョブのない `ar-*` コンテナを `docker stop -t 30` で止める。コンテナは削除しない（登録は volume に残る）。
- **起動**: 停止中のコンテナは、そのリポジトリでこのホストが実行できるジョブ（ラベルが `self-hosted`・`linux`・アーキテクチャ・`RUNNER_LABEL` に収まるもの）が `RUNNER_CTL_START_DELAY` 秒以上キューに残ったときに起動する。動かすコンテナは `RUNNER_CTL_MAX_RUNNING` 個まで。待っているジョブ 1 件につき停止中のコンテナを 1 つ起動するので、1 件のジョブで全レプリカが起きることはない。
- **保活**: GitHub は、14 日間接続のない非 ephemeral の runner の登録を自動で削除する。`RUNNER_CTL_KEEPALIVE_DAYS`（既定 7）日停止したままのコンテナは、ジョブがなくても、古いものから `RUNNER_CTL_MAX_RUNNING` の範囲で起動する。そのあとはアイドル停止でまた止まる。最後の接続は、コンテナの最終停止時刻（一度も動いていなければ作成時刻）で代用するので、状態ファイルは要らない。
- **優先順位**: ホストごとに `RUNNER_CTL_START_DELAY` を変える（例: 60 秒と 120 秒。主ホストの追加レプリカは数秒）。起動の判断は tick のときだけなので、タイマーの間隔より短い遅延は意味がない。ジョブは主ホストがすぐ取り、次に遅延の短い副ホスト、誰も取らなかったときだけ他の副ホストが起動する。

対象は、指定したリポジトリの `ar-*` コンテナだけ。キューの確認は条件付きリクエストで行う（`304` はレート制限に数えられない）。

~~~sh
sudo apt-get install -y jq curl                  # docker は入っている前提
mkdir -p ~/.config/runner-ctl
cp systemd/runner-ctl.env.example ~/.config/runner-ctl/env     # パスと数値を編集する
printf '%s\n' OWNER/REPO ... > ~/.config/runner-ctl/repos     # このホストのリポジトリ
install -m 600 /dev/null ~/.config/runner-ctl/token            # 作ったファイルにトークンを貼る
bash runner-ctl.sh status
bash runner-ctl.sh tick --dry-run                              # 何をするかだけ表示する
~~~

トークンは、対象のリポジトリに *Actions* の読み取り権限だけを付けた fine-grained personal access token。トークン、リポジトリ一覧、env ファイルはリポジトリの外に置く。1 分ごとに動かすには、`systemd/runner-ctl.service` と `systemd/runner-ctl.timer` を `~/.config/systemd/user/` にコピーし、service のパスを直してから次を実行する。

~~~sh
systemctl --user daemon-reload && systemctl --user enable --now runner-ctl.timer
loginctl enable-linger "$USER"                    # ログインしなくてもタイマーを動かし続ける
~~~

| 変数 | 既定値 | 意味 |
|---|---|---|
| `RUNNER_CTL_REPOS_FILE` / `RUNNER_CTL_REPOS` | 必須 | リポジトリ（`OWNER/REPO`）。ファイルは 1 行に 1 つ、変数は空白区切り |
| `RUNNER_CTL_TOKEN_FILE` | 必須 | トークンのファイル（権限 600） |
| `RUNNER_CTL_IDLE_MINUTES` | `15` | アイドルがこの分数続いたら止める |
| `RUNNER_CTL_START_DELAY` | `60` | この秒数以上キューに残ったジョブのときに起動する |
| `RUNNER_CTL_MAX_RUNNING` | `4` | このスクリプトが管理するコンテナの同時起動数の上限 |
| `RUNNER_CTL_KEEPALIVE_DAYS` | `7` | この日数停止したままのコンテナを、ジョブがなくても起動する（`0` で無効） |
| `RUNNER_CTL_KEEP_PRIMARY` | `0` | `1` で `ar-<repo>`（1 つ目）に触れない。主ホスト用 |
| `RUNNER_CTL_STATE_DIR` | `~/.local/state/runner-ctl` | 状態と API のキャッシュ |
| `RUNNER_LABEL` | `linux-sh` | このホストの runner のラベル（`setup.sh` と同じ） |

停止中の runner はオフラインなので、ジョブはその起動を待つ。通常の停止の後なら、起動から数秒でオンラインに戻る（クラッシュや強制終了の場合は、[Updating the image on a host](../README-jp.md#updating-the-image-on-a-host) の "A session for this runner already exists" を参照）。

### Tuning the delays

GitHub は、キューに入ったジョブを、同じラベルの空いている runner のどれかに渡し、どれになるかは指定できない。特定のホストを優先する唯一の方法は、ほかのホストの起動を遅らせること。実測例（1 回 11 ジョブのリポジトリ 1 つ、amd64 の主ホストにレプリカ 4、溢れ用に Raspberry Pi 2 台）:

- Pi の起動遅延が 60 秒だと、主ホストなら約 35 秒で終わるジョブを Pi が取り、206 秒かかった。Pi はアイドル停止までオンラインのままで、次のジョブも取った。全体は約 100 秒のところ 496 秒になった。
- Pi の遅延を 240 秒、アイドル停止を 5 分にすると、全ジョブが主ホストで処理され、全体は 89〜101 秒になった。

そのため、遅いホストの遅延は、速いホストの追加レプリカのコールドスタート（タイマー 20 秒で約 20〜60 秒）より十分長く、アイドル停止は短くする。主ホストの追加レプリカは、遅延を短く（数秒）、アイドル停止を長め（約 10 分。アイドルの runner は約 90MiB）にして、連続する push に対して温めておく。コールドスタートは最初のジョブに約 15〜60 秒を足す。タイマーは、副ホストより主ホストで短い間隔（例: 20 秒）にする。

## Removing a runner

~~~sh
bash setup.sh uninstall OWNER/REPO
~~~

全レプリカについて、GitHub 側の登録を解除し（停止中のコンテナは先に起動する）、コンテナを停止・削除して、volume も削除する。リポジトリの追加レプリカだけを外すときは、`ar-<repo>` を残して 1 つずつ手で解除する。

~~~sh
token=$(gh api -X POST repos/OWNER/REPO/actions/runners/remove-token --jq .token)
docker start ar-<repo>-2 && sleep 3
docker exec ar-<repo>-2 ./config.sh remove --token "$token"
docker stop -t 30 ar-<repo>-2 && docker rm ar-<repo>-2 && docker volume rm ar-<repo>-2 ar-<repo>-2-pre-commit
~~~

`runner-ctl` を止めるだけでも害はない。停止したままの追加レプリカは、14 日後に GitHub 側で登録が自動削除される。

---
*この文書には英語版 [runner-operations.md](runner-operations.md) があります。編集時は同一コミットで更新してください。*
