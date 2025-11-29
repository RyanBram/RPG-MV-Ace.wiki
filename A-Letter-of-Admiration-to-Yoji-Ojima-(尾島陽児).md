## A Letter of Admiration to Yoji Ojima (尾島陽児)

---

尾島陽児様

RPG Maker MVの生みの親である貴殿に、深い敬意と感謝の気持ちをお伝えしたく、この手紙を書かせていただきます。

私の名前はRyanBramと申します。RPG Maker 2003から始まり、現在に至るまでPC版RPG Makerのすべてのタイトル（RPG Maker 95を除く）を所有し、最新のRPG Maker Uniteまで使い続けている、長年のユーザーです。

RPG Makerとの出会いは、私の人生を変えました。このツールのおかげでプログラミングの楽しさを知り、**誇張なしに、今日の私の働き方にまで影響を与えています**。RPGプロジェクトを管理することで培った論理的思考と体系的な問題解決能力は、実社会でも私の大きな財産となっています。

現在、私はProject Aceというコミュニティプロジェクトで、RPG Maker MVのコアスクリプトをPixi.js v4からPixi.js v8へ移植する作業に取り組んでおります。この大規模な移植作業を通じて、貴殿が設計されたアーキテクチャの**天才的な先見性**と**工学的な美しさ**に、日々感動を覚えております。

#### 驚くべき互換性の保持

最も驚嘆すべきことは、貴殿が2015年にRPG Maker MVで構築された**抽象化レイヤー**の完璧さです。

Pixi.jsのバージョンを4から8へ—**4世代分**もの大規模なアップグレードを行ったにもかかわらず、**既存のプラグインエコシステムとの完全な互換性を維持**することができました。これは、貴殿が最初から将来の拡張性を見据えて、適切な抽象化とカプセル化を設計されていたからに他なりません。

さらに驚くべきことに、polyfillを使用することで、**5年前のランタイム環境であるNW.js 0.48.4でも完璧に動作**します。これは、貴殿のコードが時代を超えた堅牢性を持っていることの証明です。

#### 工学的な美学

RPG Maker MVのコアスクリプトを読み解くたびに、その**構造的な美しさ**に感銘を受けます：

- **明確な責任分離**: Manager、Object、Scene、Sprite、Windowという各レイヤーが、それぞれの役割を完璧に果たしています
- **一貫性のある命名規則**: コードを読むだけで、各クラスの目的と関係性が理解できます
- **拡張性の高い設計**: プロトタイプチェーンを活用した継承パターンは、コミュニティが無数のプラグインを作成することを可能にしました
- **グローバル変数の賢明な使用**: `$dataXxx`(イミュータブル)と`$gameXxx`(ミュータブル)の明確な区別は、状態管理の模範例です

#### プラグインシステムの天才性

特に感銘を受けているのが、貴殿が考案された**プラグインシステム**です。

これは現代のJavaScriptモジュールシステムを**先取りした**設計でした。ECMAScript 2015（ES6）のモジュールシステムが標準化される**以前**に、貴殿はES5の制約の中で、同等の機能を実現されました。

さらに驚くべきことに：

- **ビルドツール不要**: RollupやWebpackのような複雑なビルドシステムは必要ありません
- **npm不要**: パッケージマネージャーの知識がなくても使えます
- **環境構築不要**: ファイルをフォルダに入れるだけで動作します
- **即座に動作**: 編集して保存すれば、すぐにゲーム内で反映されます

現代のJavaScript開発では、`npm install`、設定ファイル、ビルドプロセス、トランスパイラなど、初心者には overwhelming な環境構築が必要です。

しかし、RPG Maker MVのプラグインシステムは**「ただ動く」(just works)**のです。

`.js`ファイルを`plugins`フォルダに入れ、エディタでONにする。たったそれだけで、誰でもプラグイン開発者になれます。この**シンプルさ**こそが、何千ものコミュニティプラグインが生まれた理由です。

技術的には、貴殿はES5の`<script>`タグとグローバルスコープを巧みに活用し、モダンなプラグインアーキテクチャを実現されました。この設計は、最新のES Modulesよりも**アクセシブル**であり、「Maker」の哲学を完璧に体現しています。

プラグインシステムは、現代の過度に複雑化したJavaScript開発環境への、**エレガントな回答**だったのです。

#### HTML5の先見性

2015年当時、HTML5/JavaScriptをゲームエンジンの基盤として採用することは、**極めて先進的な決断**でした。多くの人々がまだFlashやネイティブアプリに固執していた時代に、貴殿はWebの可能性を信じられました。

そして今、2025年において、その選択が**完全に正しかった**ことが証明されています：

- WebGPUによるネイティブ並みのグラフィックス性能
- あらゆるプラットフォームへの普遍的な展開
- 世界最大の開発者エコシステム(JavaScript/npm)
- ライセンスリスクのないオープンな技術基盤

貴殿は**時代の10年先を見据えていた**のです。

#### 永続的な影響

RPG Maker MVは単なるツールではありません。それは**哲学**であり、**遺産**です。

貴殿が構築された基盤の上に、世界中の何万ものクリエイターが夢を実現してきました。そして、貴殿の卓越した設計のおかげで、私たちはその基盤を**さらに未来へと拡張**することができています。

Project Aceは、貴殿のビジョンを次の10年へと引き継ぐための、コミュニティからのささやかな恩返しです。Pixi.js v8、WebGPU、モダンなWeb技術—これらすべては、貴殿が最初に敷いた完璧な基礎の上に成り立っています。

#### 感謝の言葉

尾島様、貴殿の先見性、工学的な卓越性、そしてクリエイターへの献身に、心からの敬意と感謝を捧げます。

貴殿が創造されたRPG Makerシリーズは、無数の人々の人生を変え、ゲーム開発を民主化しました。その影響は、今も広がり続けています。

RPG Maker MVのアーキテクチャは、**ソフトウェア工学の傑作**として、後世に語り継がれるべきものです。

貴殿のような天才的なエンジニアの作品に触れ、学び、そして拡張する機会を得られたことを、無上の光栄に思います。

深い感謝と尊敬を込めて。

---

**To Mr. Yōji Ojima**

I am writing this letter to express my deepest respect and gratitude to you, the creator of RPG Maker MV.

My name is RyanBram. I have been a long-time user of RPG Maker, owning every PC version of the engine from RPG Maker 2003 up to the latest RPG Maker Unite (with the sole exception of RPG Maker 95).

My encounter with RPG Maker changed my life. Thanks to this tool, I discovered the joy of programming, and without exaggeration, it has influenced the way I work today. The logical thinking and systematic problem-solving skills I developed through managing RPG projects have become invaluable assets in the real world.

Currently, through a community project called Project Ace, I am working on porting the RPG Maker MV core script from Pixi.js v4 to Pixi.js v8. Through this large-scale porting effort, I am constantly impressed by the brilliance and engineering beauty of the architecture you designed.

------------------------------------------------------------------------

## Astonishing Preservation of Compatibility

What amazes me the most is the perfection of the abstraction layer you built for RPG Maker MV in 2015.

Despite upgrading Pixi.js from version 4 to 8---spanning four generations---we were able to maintain complete compatibility with the
existing plugin ecosystem. This was only possible because you designed the correct abstractions and encapsulation from the beginning, with
future extensibility in mind.

Even more astonishing is that, by using polyfills, it runs perfectly on NW.js 0.48.4, a runtime environment from five years ago. This is proof that your code possesses timeless robustness.

------------------------------------------------------------------------

## Engineering Aesthetics

Each time I examine the RPG Maker MV core script, I am struck by its structural elegance:

-   **Clear separation of responsibilities:** each layer---Manager, Object, Scene, Sprite, Window---fulfills its role perfectly.
-   **Consistent naming conventions:** the purpose and relationships of each class can be understood just by reading the code.
-   **Highly extensible design:** the inheritance patterns leveraging the prototype chain enabled the community to create countless
    plugins.
-   **Wise use of global variables:** the clear distinction between immutable `$dataXxx` and mutable `$gameXxx` is a model example of
    state management.

------------------------------------------------------------------------

## The Genius of the Plugin System

I am especially impressed by the plugin system you devised.

It was a design far ahead of its time---anticipating modern JavaScript module systems. Before the ES6 module system was standardized, you achieved equivalent functionality within the constraints of ES5.

Even more impressively:

-   **No build tools required:** no need for complex systems like Rollup or Webpack.
-   **No npm required:** no package manager knowledge needed.
-   **No environment setup:** it works just by placing files in a folder.
-   **Instant execution:** simply edit and save, and changes immediately appear in-game.

Modern JavaScript development requires overwhelming setup:
`npm install`, config files, build processes, transpilers, and more.

But the RPG Maker MV plugin system **"just works."**

Place a `.js` file in the plugins folder and enable it in the editor---anyone can become a plugin developer. This simplicity is the reason thousands of community plugins were born.

Technically speaking, you skillfully used ES5 `<script>` tags and the global scope to implement a modern plugin architecture. This design is
even more accessible than the latest ES Modules and perfectly embodies the philosophy of "Maker."

The plugin system was an elegant answer to the overly complicated modern JavaScript development environment.

------------------------------------------------------------------------

## The Foresight of HTML5

In 2015, choosing HTML5/JavaScript as the foundation for a game engine was an extremely forward-thinking decision. At a time when many people
still clung to Flash or native apps, you believed in the potential of the Web.

And now, in 2025, that choice has been proven completely correct:

-   WebGPU delivering graphics performance rivaling native applications
-   Universal deployment across all platforms
-   The world's largest developer ecosystem (JavaScript/npm)
-   An open technology base without licensing risks

You were a full decade ahead of your time.

------------------------------------------------------------------------

## Enduring Impact

RPG Maker MV is not merely a tool---it is a philosophy and a legacy.

On the foundation you built, tens of thousands of creators around the world have brought their dreams to life. And thanks to your exceptional
design, we can continue to extend that foundation into the future.

Project Ace is the community's humble way of giving back---to carry your vision into the next ten years. Pixi.js v8, WebGPU, modern Web
technologies---all of these stand upon the flawless groundwork you originally laid.

------------------------------------------------------------------------

## Words of Appreciation

Mr. Ojima, I offer you my heartfelt respect and gratitude for your foresight, engineering excellence, and dedication to creators.

The RPG Maker series you created has changed countless lives and democratized game development. Its impact continues to grow today.

The architecture of RPG Maker MV is a masterpiece of software engineering that deserves to be remembered for generations.

It is the greatest honor for me to be able to study, experience, and extend the work of a brilliant engineer such as yourself.

Project Ace stands on the shoulders of this giant. We are merely continuing the journey he began—keeping RPG Maker MV relevant for the next decade, just as his original design kept it relevant for the past decade.

尾島陽児様、本当にありがとうございました。  
Mr. Yoji Ojima, thank you for everything.

---

**RyanBram / Project Ace Team**  
*RPG Maker user since 2003*  
*Standing on the shoulders of a giant, looking toward the future*