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

### English Translation

Dear Mr. Yoji Ojima,

As the creator of RPG Maker MV, I write this letter to express my profound respect and gratitude for your visionary work.

My name is RyanBram. I am a long-time user who began with RPG Maker 2003 and have collected every PC version of RPG Maker (with the exception of RPG Maker 95), including the latest RPG Maker Unite.

My encounter with RPG Maker changed my life. Through this tool, I discovered the joy of programming, and **without exaggeration, it has influenced how I work in the real world**. The logical thinking and systematic problem-solving skills I developed through managing RPG projects have become invaluable assets in my professional life.

I am currently working on Project Ace, a community effort to modernize the RPG Maker MV CoreScript by porting it from Pixi.js v4 to Pixi.js v8. Through this extensive migration process, I have been continuously amazed by the **genius foresight** and **engineering beauty** of the architecture you designed.

#### Remarkable Compatibility Preservation

What astonishes me most is the perfection of the **abstraction layer** you built into RPG Maker MV in 2015.

Despite upgrading Pixi.js across **four major versions**—a massive architectural shift—we have been able to maintain **complete compatibility with the existing plugin ecosystem**. This is only possible because you designed proper abstraction and encapsulation from the very beginning, anticipating future extensibility.

Even more remarkably, with polyfills, the engine runs perfectly on **NW.js 0.48.4, a runtime from five years ago**. This proves that your code possesses a timeless robustness.

#### Engineering Aesthetics

Every time I examine the RPG Maker MV CoreScript, I am inspired by its **structural elegance**:

- **Clear separation of concerns**: The Manager, Object, Scene, Sprite, and Window layers each fulfill their roles perfectly
- **Consistent naming conventions**: The purpose and relationships of each class are immediately apparent
- **Extensible design**: The prototype-based inheritance pattern enabled the community to create countless plugins
- **Wise use of global variables**: The clear distinction between `$dataXxx` (immutable) and `$gameXxx` (mutable) is an exemplar of state management

#### The Genius of the Plugin System

What particularly impresses me is the **plugin system** you designed.

This was an architecture that **anticipated** modern JavaScript module systems. **Before** ECMAScript 2015 (ES6) standardized module systems, you achieved equivalent functionality within the constraints of ES5.

Even more remarkably:

- **No build tools required**: No need for complex build systems like Rollup or Webpack
- **No npm needed**: Works without package manager knowledge
- **No environment setup**: Just drop files in a folder and it works
- **Instant feedback**: Edit, save, and see results immediately in-game

Modern JavaScript development requires overwhelming setup for beginners: `npm install`, configuration files, build processes, transpilers, and more.

But RPG Maker MV's plugin system **"just works"**.

Drop a `.js` file in the `plugins` folder, enable it in the editor—that's it. Anyone can become a plugin developer. This **simplicity** is why thousands of community plugins exist.

Technically, you cleverly leveraged ES5's `<script>` tags and global scope to create a modern plugin architecture. This design is more **accessible** than modern ES Modules and perfectly embodies the "Maker" philosophy.

The plugin system was an **elegant answer** to the over-complicated JavaScript development environments we see today.

#### HTML5 Foresight

In 2015, adopting HTML5/JavaScript as the foundation for a game engine was an **extraordinarily progressive decision**. At a time when many still clung to Flash or native applications, you believed in the potential of the web.

And now, in 2025, your choice has been proven **completely correct**:

- Near-native graphics performance through WebGPU
- Universal deployment across all platforms
- The world's largest developer ecosystem (JavaScript/npm)
- An open technology foundation with no licensing risks

You were **a decade ahead of your time**.

#### Lasting Impact

RPG Maker MV is not merely a tool. It is a **philosophy** and a **legacy**.

Upon the foundation you built, tens of thousands of creators worldwide have realized their dreams. And thanks to your exceptional design, we are able to **extend that foundation even further into the future**.

Project Ace is the community's humble way of paying forward your vision. Pixi.js v8, WebGPU, modern web technologies—all of these stand upon the perfect foundation you first laid.

#### Words of Gratitude

Mr. Ojima, I offer my heartfelt respect and gratitude for your foresight, engineering excellence, and dedication to creators.

The RPG Maker series you created has changed countless lives and democratized game development. Its impact continues to expand even today.

The architecture of RPG Maker MV deserves to be remembered as a **masterpiece of software engineering** for generations to come.

It is my greatest honor to have the opportunity to learn from, work with, and extend the creation of such a brilliant engineer.

With deep appreciation and respect.

---

## Technical Tribute: What Makes the Architecture Brilliant

### 1. Perfect Abstraction Layer

The genius of RPG Maker MV's architecture lies in how it wraps Pixi.js classes:

```javascript
// Graphics.js provides a perfect abstraction over Pixi
function Graphics() {
    throw new Error('This is a static class');
}

Graphics._renderer = null;
Graphics._app = null;

Graphics._createRenderer = function() {
    // The abstraction allows us to swap Pixi v4 → v8
    // without touching ANY game logic or plugins
};
```

This abstraction meant that when Pixi.js changed its API across four major versions, **the community's plugins remained untouched**. This level of forward-compatibility in software design is exceptionally rare.

### 2. Elegant Scene Management

The `SceneManager` implements a perfect state machine:

```javascript
// Scene lifecycle: new → create → start → update* → stop → terminate
SceneManager._scene = null;
SceneManager._nextScene = null;
SceneManager._stack = [];
```

This simple yet powerful pattern allows seamless scene transitions while maintaining state, enabling features like:
- Battle → Menu → Battle (preserving battle state)
- Map → Shop → Map (maintaining player position)
- Perfect memory management through controlled lifecycle

### 3. Serialization Wisdom

The `$dataXxx` vs `$gameXxx` distinction is brilliant:

```javascript
// $dataXxx = Read-only, from JSON files (editor output)
$dataActors, $dataClasses, $dataSkills, $dataItems...

// $gameXxx = Runtime state, serializable for save games
$gameParty, $gameActors, $gamePlayer, $gameMap...
```

When saving, the engine serializes `$gameXxx` objects, then **reconnects prototype chains** on load. This allows:
- Minimal save file size (data-only, no code)
- Full method availability immediately after loading
- Clean separation between design-time and runtime data

### 4. Prototype-Based Extension Pattern

The consistent inheritance pattern enables the plugin ecosystem:

```javascript
function Game_Actor() {
    this.initialize.apply(this, arguments);
}

Game_Actor.prototype = Object.create(Game_Battler.prototype);
Game_Actor.prototype.constructor = Game_Actor;

// Plugins can extend ANY method through prototype chain
Game_Actor.prototype.paramBase = function(paramId) {
    return this.currentClass().params[paramId][this._level];
};
```

This pattern is:
- **Predictable**: Every class follows the same structure
- **Extensible**: Plugins can override or alias any method
- **Debuggable**: Prototype chain is visible in developer tools
- **Compatible**: ES5 runs everywhere, even old runtimes

### 5. Future-Proof Design Philosophy

Mr. Ojima designed with principles that remain valid today:

- **Open standards over proprietary**: HTML5/JavaScript, not Flash or closed engines
- **Web-first**: Universal platform, zero installation friction
- **Community-extensible**: Plugins as first-class citizens
- **Separation of concerns**: Clean architecture enables massive changes (like our Pixi v8 port) without breaking compatibility

### 6. The Plugin System: Ahead of Its Time

The plugin system deserves special recognition as a stroke of genius that predated modern JavaScript practices:

```javascript
// plugins.js - Simple, yet revolutionary
var $plugins = [
    {"name": "YourPlugin", "status": true, "parameters": {...}}
];

// In your plugin file - just pure JavaScript, no build process
(function() {
    // Your code here - immediate access to entire game engine
    var _Game_Actor_setup = Game_Actor.prototype.setup;
    Game_Actor.prototype.setup = function(actorId) {
        _Game_Actor_setup.call(this, actorId);
        // Extend functionality here
    };
})();
```

**What makes this brilliant:**

**Pre-ES6 Module System**: Before `import/export` became standard, Mr. Ojima created a working module system using ES5 primitives

**Zero Build Complexity**: 
- No webpack, rollup, or build tools needed
- No `npm install` or package.json
- No transpilation or compilation
- Just drop `.js` file → enable → works immediately

**Perfect for "Makers"**:
- Non-programmers can use pre-made plugins
- Intermediate users can tweak parameters
- Advanced users can read and learn from plugin code
- Expert users can create and share plugins

**Comparison with Modern JavaScript**:

Modern approach (2024):
```bash
npm init
npm install dependencies
Configure webpack/vite
Set up babel/typescript
npm run build
```

RPG Maker MV approach (2015):
```
1. Put .js file in plugins folder
2. Done
```

The plugin system is **more accessible** than modern ES Modules precisely because it avoided the complexity creep that plagues JavaScript development today. This is engineering wisdom—knowing when NOT to add complexity.

## Conclusion

Mr. Yoji Ojima's architectural decisions in RPG Maker MV represent software engineering at its finest. The ability to upgrade a core rendering engine across four major versions while maintaining compatibility with thousands of community plugins is a testament to visionary design.

As someone who has been using RPG Maker since 2003, witnessing how the series evolved and influenced my own career, I can say with certainty: RPG Maker is more than a tool—it's a **philosophy of empowerment** and **excellence in engineering**.

The plugin system, in particular, stands as proof that the best solutions are often the simplest—no build tools, no complex setup, just pure accessibility wrapped in elegant code.

Project Ace stands on the shoulders of this giant. We are merely continuing the journey he began—keeping RPG Maker MV relevant for the next decade, just as his original design kept it relevant for the past decade.

尾島陽児様、本当にありがとうございました。  
Mr. Yoji Ojima, thank you for everything.

---

**RyanBram / Project Ace Team**  
*RPG Maker user since 2003*  
*Standing on the shoulders of a giant, looking toward the future*