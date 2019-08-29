# 設定ファイルのフォーマット

## `repositories.yaml`
```yaml
# 検索対象としてデータを取得するリポジトリのリスト
repositories:
  # id, title, protocol は必須です。
  # protocol でリポジトリの取得方法を指定します。（現在は gitlab のみ対応。）
  # protocol の値によって属性が追加的に必要になります。
  -
    # protocol: gitlab では、namespace, name が必要。
    id: kosys-lite-ep01
    title: "コウシス! LITE #1"
    protocol: gitlab
    namespace: kosys
    name: kosys-lite-ep01
  -
    # protocol: git では、url が必要。（現在は対応していない。）
    id: kosys-ep01
    title: "こうしす! #1"
    protocol: git
    url: https://gitlab.com/kosys/kosys-ep01.git
```

## `manifest.yaml`

```yaml
tag_groups:
    -
      name: キャラクター
      # items は、 { names: ... } というオブジェクトを要素とするリストです。
      tags:
        # names には「タグのエイリアスの集合」を指定する。単一の文字列か、文字列のリストです。
        - names: [祝園アカネ, アカネ]
        - names: 少佐
        - names: 英賀保芽依
    -
      category: author
      tags:
        - names: [Butameron, 豚メロン, 井二かける, Kakeru IBUTA, IBUTA Kakeru]
        # generic_replacement は、複数の古いタグを別の名前で上書きして総称するときに使います。
        - generic_replacement: 藻
          names: 水雪
```

## `*.*.yaml`

```yaml
mode: merge
selector: ["*.psd", "*.png"]
tags: [祝園アカネ]
```

```yaml
descendants:
  mode: override
directory:
  tags: [動画]
items:
  bg_light.psd:
    mode: override
    tags: [背景]
  grid.ai:
    tags:
  kosys-logo.ai:
    tags: [ロゴ]
  logo-anime.aep:
    tags: [ロゴ]
  OP_C01.aep:
```
