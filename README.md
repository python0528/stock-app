# ストックアプリ

## 概要
商品情報を管理する在庫管理アプリです。

## データ構造（Mermaid）

```mermaid
classDiagram
    class Product {
        +int id
        +string name
        +string category
        +int stock
        +int price
    }

    class StockApp {
        +Product[] products
    }

    StockApp "1" --> "*" Product : manages
