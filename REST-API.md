All data in the application are available via a public REST API at ``/rest/``.

## General: List Views

All list views return a response with the following form:

```json
{
    "count": [N],
    "next": "http://.../rest/.../?limit=[L]&offset=[O+L]",
    "previous": "http://.../rest/.../?limit=[L]&offset=[O-L]",
    "results": []
}
```

Where ``[N]`` is the total number of results available, ``[L]`` is the number of results per page, and ``[O]`` is the current item offset.

The following GET parameters are common to all list views:

| Parameter      | Default | Description                                               |
| :------------- | :------ | :-------------------------------------------------------- |
| ``offset``     | 0       | The (0-based) index at which the result set should begin. |
| ``limit``      | 20      | The number of results to return.                          |

## Course Groups

A **Course Group** is a series or collection of **Courses**. For example, the Embryology course group began in the late 19th C. and continues to be held annually.

### List: ``/rest/coursegroups/``

The following GET parameters are available:

| Parameter            | Default | Description                                                             |
| :------------------- | :------ | :---------------------------------------------------------------------- |
| ``name``             | null    | Return only results whose name contains (case-insensitive) this string. |
| ``occurred_from``    | null    | Positive integer. Return course groups with constituent courses on or after this year. |
| ``occurred_through`` | null    | Positive integer. Return course groups with constituent courses on or before this year.|

