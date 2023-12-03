### Available filters

| Filter        | Description              |
|---------------|--------------------------|
| `eq`          | Is equal to              |
| `ne`          | Is not equal to          |
| `gte`         | Greater than or equal to |
| `lte`         | Less than or equal to    |
| `contains`    | Contains                 |

> **Note**
> Not all the filters have been implemented. See all [here](https://refine.dev/docs/api-reference/core/interfaceReferences/#crudfilters).

### How to use

- `eq`

    ```ts
    filters: [{
      field: "id", operator: "eq", value: 1
    }]
    ```
- `ne`

    ```ts
    filters: [{
      field: "id", operator: "ne", value: 1
    }]
    ```
- `gte`
    ```ts
    filters: [{
      field: "id", operator: "gte", value: 1
    }]
    ```
- `lte`

    ```ts
    filters: [{
      field: "id", operator: "lte", value: 1
    }]
    ```
- `contains`

    ```ts
    filters: [{
      field: "title", operator: "contains", value: "Lorem"
    }]
    ```
