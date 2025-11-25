
# ToyLib コーディング規約

## 📝 命名規則

| 種別 | スタイル | 例 |
|:---|:---|:---|
| クラス名 | PascalCase | `HeroActor`, `GravityComponent` |
| 関数名 | PascalCase | `CreateComponent()`, `Update()` |
| メンバ変数 | `m` + camelCase | `mPosition`, `mMoveSpeed` |
| 列挙型 | PascalCase | `ColliderType::C_WALL` |
| ファイル名 | クラス名と一致 | `HeroActor.h`, `HeroActor.cpp` |

---

## 🧹 コーディングスタイル

- インデント：**スペース4個**
- 制御文（`if`, `for`, `while`）：**必ず波括弧 `{}` を付ける**
- カンマの後にスペース
- 関数と関数の間は**1行空ける**

---

## 🏗️ クラス設計方針

- **Actor/Componentベース設計**
- Componentは**std::unique_ptr**所有
- 更新順制御用に**UpdateOrder**を持つ
- コピー禁止クラスは`= delete`指定

```cpp
Renderer(const Renderer&) = delete;
Renderer& operator=(const Renderer&) = delete;
```

---

## 📚 コメントルール

- クラス/関数宣言に簡単な日本語コメント
- 大きな処理のまとまりにセクションコメント

```cpp
// --- 入力処理 ---
```

---

## 🔒 constの使い方ルール

### 引数

| パターン | ルール | 例 |
|:---|:---|:---|
| 小さい型（int, float） | const不要 | `void SetHP(int hp);` |
| クラス型（Vector3など） | const参照 | `void SetPosition(const Vector3& pos);` |
| ポインタ渡し | 先変更しないならconst | `void SetOwner(const Actor* owner);` |

### 関数

- メンバを変更しない場合：**const関数**

```cpp
Vector3 GetPosition() const;
```

### 戻り値

- コピー：**const不要**
- 参照：**const参照**

```cpp
const Matrix4& GetWorldTransform() const;
```

---

## 🧮 数学・座標系

- **左手座標系**
- **列優先行列**
- 掛け順：**Scale → Rotate → Translate**

---

## 🗃️ メモリ管理・エラー処理

- ポインタは**std::unique_ptr**中心
- **assert()**で異常検知
- ログは**std::cout**使用（将来Logger導入予定）

---

## 🎯 サンプルコード

```cpp
class HeroActor : public Actor
{
public:
    HeroActor();

    void SetPosition(const Vector3& position);
    Vector3 GetPosition() const;
    const Matrix4& GetWorldTransform() const;

private:
    Vector3 mPosition;
    Matrix4 mWorldTransform;
};
```

---

## 🛠️ 今後の拡張予定

- `mutable`の利用ルール
- `const_cast`禁止
- `constexpr`/`consteval`使い分け
- try-catch使用方針

---

# ✅ 規約まとめ

| 項目 | スタイル |
|:---|:---|
| インデント | スペース4個 |
| クラス/関数名 | PascalCase |
| メンバ変数 | m + camelCase |
| const定義 | 変更しないものすべて |
| コメント | 日本語コメントで知能化 |
