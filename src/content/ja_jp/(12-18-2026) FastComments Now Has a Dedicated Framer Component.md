[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments に専用の Framer コンポーネントが追加されました[/postlink]

{{#unless isPost}}
FastComments は現在、Framer Marketplace の無料コンポーネントです。ページや CMS テンプレートにドロップし、プロパティパネルでテナント ID を設定して公開してください。コンポーネントはコメントスレッドに合わせてサイズが調整され、貼り付けるコードはありません。
{{/unless}}

{{#isPost}}

### 新機能

FastComments は、Framer サイトにコメントを追加するためのネイティブな Framer コードコンポーネントを提供するようになりました。名前は `FastComments` で、<a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a> の無料コンポーネントとして掲載されています。プロジェクトに追加し、ページにドロップして、プロパティパネルから設定します。コードは不要です。

これまで、Framer サイトに FastComments を導入するには、HTML スニペットを Embed ブロックに貼り付ける必要がありました。Framer の Embed ブロックは固定高さで自動リサイズされないため、旧ガイドでは同様に固定高さの Streaming Chat ウィジェットを推奨していました。新しいコンポーネントはコメントスレッドに合わせてサイズが調整されます。

### はじめに

1. <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace の FastComments</a> を開き、プロジェクトに追加します。コンポーネントの URL をコピーしてキャンバスに貼り付けることもできます。
2. コンポーネントをページに、または CMS コレクションページテンプレートにドロップすると、各記事や CMS アイテムが自動的に独自のスレッドを持ちます。
3. プロパティパネルで **Tenant ID** を設定します。自分の ID は <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">こちら</a> で確認できます。
4. サイトのドメインをアカウントに追加します。<a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">こちら</a> から設定してください。
5. 公開します。

Framer エディタのキャンバスには静的なプレースホルダーが表示されます。ライブウィジェットはプレビューと公開サイトで動作するため、そこで作業結果を確認してください。

### プロパティパネル

すべてはプロパティパネルから設定します:

- **Tenant ID**: あなたの FastComments テナント ID。
- **Widget**: Comments または Streaming Chat。
- **Thread**: Per Page（ページパスを使用）または Custom ID（**Thread ID** フィールドを追加）。
- **Region**: US または EU。EU はデータを EU 内に保存します。
- **Dark BG**: ダークセクション用にウィジェットをライトテキストに切り替えます。
- **Locale**: 例 `de_de`。

### 取得できるもの

コメントはページリフレッシュなしでリアルタイムに更新されます。AI の一次モデレーションによりスパムや不正利用は短いレビューキューで保留されます。広告はなく、オーディエンスデータを販売することもありません。プランは月額 $0.99 からです。

### ドキュメンテーション

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Framer インストールガイド</a> がセットアップをカバーしています。コンポーネントのソースは MIT ライセンスの下で <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a> に公開されています。

### 試してみる

インストール前に動作を確認したい場合は、公開された Framer サイト上の <a href="https://sociable-yucca-405238.framer.app/" target="_blank">ライブ例</a> をご覧ください。

### 結論

サイトが Framer で構築されている場合は、Marketplace からコンポーネントを追加し、Tenant ID を設定して公開してください。いつでも、問題があれば下のコメントでお知らせください。

それでは、よろしく！

{{/isPost}}