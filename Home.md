Welcome to the homeCarenavi_3rd wiki!

```mermaid
erDiagram

  areas ||--|{ prefectures: ""
  prefectures ||--|{ municipalities: ""

  areas {
    bigint id
    string name
  }

  

  prefectures {
    bigint area_id
    bigint id
    string name
  }

  municipalities {
    bigint area_id
    bigint prefectures_id
    bigint id
    string name
  }
```