# 🚀 開発導入・設定マニュアル

チーム `nas-club-dev` へようこそ！
開発に参加するために、まずはこのページの手順に従って各自の環境構築を行ってください。

---

## 1. GitHubアカウントの作成（Google連携）

会社のGoogleアカウント（`@go.nas-club.co.jp`）を使用して登録します。

1. **[GitHubサインアップページ](https://github.com/signup)** へアクセス。
2. **[Continue with Google]** を選択し、会社のGoogleアカウントでログイン。
3. **Username（ユーザー名）の決定:** 以下の命名規則を**必ず**守ってください。
    * **規則:** `名前の頭文字 - 姓 - nas` （すべて半角英小文字・ハイフン区切り）
    * **例（作田の場合）:** `j-sakuda-nas`
4. 画面の指示に従い、パズル認証とメールコード認証を完了させてください。

---

## 2. ツールのインストール

各自のPCに以下の2つのツールをインストールしてください。

* **Git:** [公式サイト](https://git-scm.com/) から。設定はすべて「Next」でOKです。
* **VS Code:** [公式サイト](https://code.visualstudio.com/) から。

---

## 3. Gitのユーザー情報設定（重要：会社アカウント）

GitHubの履歴に誰の作業か正しく残るよう、必ず**会社のメールアドレス**を設定します。
VS Codeのターミナル（またはコマンドプロンプト）を開き、以下の2行を1つずつ実行してください。

```bash
# 1. 氏名の設定（実名を半角英字で「名 姓」の順）
git config --global user.name "Jyunpei Sakuda"

# 2. メールアドレスの設定（会社のアドレス）
git config --global user.email "jyunpei_sakuda@go.nas-club.co.jp"
[!IMPORTANT]
※注意: 上記は作田リーダーの設定例です。必ず自分の氏名・アドレスに書き換えて実行してください。

4. VS Code 推奨拡張機能
開発効率とミスの防止のため、以下の4点を必ずインストールしてください。

Japanese Language Pack: VS Codeのメニューを日本語化します。

Git Graph: 開発履歴の枝分かれをグラフで視覚化します。

GitHub Pull Requests and Issues: VS Code上でプルリクエストの作成・確認ができます。

GitLens: 「誰が・いつ・どのコミットで書いた行か」をエディタ上に表示します。

5. 困ったときは
設定がうまくいかない、または手順に不明点がある場合は、作田まで相談してください。


---