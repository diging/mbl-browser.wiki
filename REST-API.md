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

### Details: ``/rest/coursegroups/[id]/``

Sample response:

```json
{
    "name": "Science Journalism Program",
    "url": "http://mbl-history.herokuapp.com/rest/coursegroups/6/",
    "number_of_courses": 3,
    "courses": [
        {
            "name": "Science Journalism Program 2003",
            "url": "http://mbl-history.herokuapp.com/rest/courses/444/",
            "number_of_attendees": 104,
            "year": 2003
        },
        {
            "name": "Science Journalism Program 2004",
            "url": "http://mbl-history.herokuapp.com/rest/courses/447/",
            "number_of_attendees": 88,
            "year": 2004
        },
        {
            "name": "Science Journalism Program 2002",
            "url": "http://mbl-history.herokuapp.com/rest/courses/515/",
            "number_of_attendees": 104,
            "year": 2002
        }
    ]
}
```

## Courses

A course is a single event that occurred at the MBL in a particular year. Usually (but not always) courses will have one or more instructors, and usually (but not always) one or more students/other participants.

### List: ``/rest/courses/``

The following GET parameters are available:

| Parameter            | Default | Description                                                             |
| :------------------- | :------ | :---------------------------------------------------------------------- |
| ``name``             | null    | Return only results whose name contains (case-insensitive) this string. |
| ``occurred_from``    | null    | Positive integer. Return courses that occurred in or after this year.   |
| ``occurred_through`` | null    | Positive integer. Return courses that occurred in or before this year.  |

### Details: ``/rest/courses/[id]/``

Sample response:

```json
{
    "name": "Embryology 1919",
    "url": "http://mbl-history.herokuapp.com/rest/courses/1/",
    "is_part_of": [
        {
            "name": "Embryology",
            "url": "http://mbl-history.herokuapp.com/rest/coursegroups/36/",
            "number_of_courses": 144
        }
    ],
    "attendees": [
        {
            "last_name": "Kreidel",
            "first_name": "George A",
            "url": "http://mbl-history.herokuapp.com/rest/people/290/",
            "role": [
                "Student"
            ]
        },
        ...
        {
            "last_name": "Heizer",
            "first_name": "Helen S",
            "url": "http://mbl-history.herokuapp.com/rest/people/39444/",
            "role": [
                "Student"
            ]
        }
    ],
    "number_of_attendees": 152,
    "year": 1919
}
```