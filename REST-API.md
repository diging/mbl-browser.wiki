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

## People

The original data source for **Person** records were names as they appeared in archival records, which were manually transcribed. Subsequently, these names were lightly normalized to resolve minor typographic errors, and then we gently matched and merged some names based on common spelling variations and institutional affiliations.

### List: ``/rest/people/``

The following GET parameters are available:

| Parameter            | Default | Description                                                             |
| :------------------- | :------ | :---------------------------------------------------------------------- |
| ``last_name``             | null    | Return only results whose last name contains (case-insensitive) this string. |
| ``first_name``             | null    | Return only results whose first name contains (case-insensitive) this string. |
| ``affiliation``    | null    | Return only results who have an affiliation whose name contains this value.   |
| ``location`` | null    | Return only results who have a location whose name contains this value.   |
| ``is_investigator`` | null    | ``true`` or ``false``. Return only results who were investigators.  |

### Details: ``/rest/people/[id]/``

Sample response:

```json
{
    "last_name": "Anderson",
    "first_name": "Everett",
    "url": "http://mbl-history.herokuapp.com/rest/people/19336/",
    "number_of_courses": 7,
    "is_investigator": true,
    "number_of_affiliations": 6,
    "affiliations": [
        {
            "name": "University Of Massachusetts",
            "url": "http://mbl-history.herokuapp.com/rest/institutions/37/",
            "positions": [
                {
                    "position": "Professor Of Zoology",
                    "year": 1964
                },
                ...
                {
                    "position": "Professor Of Zoology",
                    "year": 1971
                }
            ]
        },
        {
            "name": "Laboratory Of Human Reproduction Harvard University Medical School",
            "url": "http://mbl-history.herokuapp.com/rest/institutions/404/",
            "positions": [
                {
                    "position": "Professor Of Anatomy And Associate Director",
                    "year": 1978
                }
            ]
        },
        {
            "name": "Harvard Medical School",
            "url": "http://mbl-history.herokuapp.com/rest/institutions/622/",
            "positions": [
                {
                    "position": "Professor Of Anatomy",
                    "year": 1972
                },
                {
                    "position": "Professor Of Anatomy",
                    "year": 1973
                },
                ...
                {
                    "position": "",
                    "year": 2000
                }
            ]
        },
        {
            "name": "Fisk University",
            "url": "http://mbl-history.herokuapp.com/rest/institutions/755/",
            "positions": [
                {
                    "position": "Graduate Student",
                    "year": 1950
                }
            ]
        },
        {
            "name": "Harvard University",
            "url": "http://mbl-history.herokuapp.com/rest/institutions/837/",
            "positions": [
                {
                    "position": "",
                    "year": 1973
                },
                {
                    "position": "",
                    "year": 1977
                }
            ]
        },
        {
            "name": "Laboratory Of Human Reproduction And Reproductive Biology Harvard University Medical School",
            "url": "http://mbl-history.herokuapp.com/rest/institutions/6837/",
            "positions": [
                {
                    "position": "Professor Of Anatomy And Associate Director",
                    "year": 1977
                }
            ]
        }
    ],
    "courses": [
        {
            "name": "Developmental Biology 1977",
            "url": "http://mbl-history.herokuapp.com/rest/courses/524/",
            "role": [
                "Special Lecturer"
            ]
        },
        ...
        {
            "name": "Zoology 1950",
            "url": "http://mbl-history.herokuapp.com/rest/courses/981/",
            "role": [
                "Student"
            ]
        }
    ],
    "locations": [
        {
            "name": "amherst",
            "url": "http://mbl-history.herokuapp.com/rest/locations/64/",
            "year": [
                1968,
                1969
            ]
        }
    ],
    "investigation": [
        {
            "subject": "",
            "role": "Independent",
            "year": 1964
        },
        ...
        {
            "subject": "",
            "role": "Library Readers",
            "year": 2000
        }
    ]
}
```

## Institutions

These were originally transcribed from archival records, and then lightly normalized and disambiguated.

### List: ``/rest/institutions/``

The following GET parameters are available:

| Parameter            | Default | Description                                                             |
| :------------------- | :------ | :---------------------------------------------------------------------- |
| ``name``             | null    | Return only results whose name contains (case-insensitive) this string. |

### Details: ``/rest/institutions/[id]/``

Sample response:

```json
{
    "name": "College Misericordia",
    "url": "http://mbl-history.herokuapp.com/rest/institutions/10/",
    "affiliates": [
        {
            "last_name": "Hage",
            "first_name": "Brenda",
            "url": "http://mbl-history.herokuapp.com/rest/people/36744/",
            "positions": [
                {
                    "position": "",
                    "year": 2005
                }
            ]
        }
    ],
    "number_of_affiliates": 1
}
```

## Locations

These were originally transcribed from archival records, and then lightly normalized and disambiguated.

### List: ``/rest/locations/``

Sample result:

```json
{
    "name": "chile",
    "url": "http://mbl-history.herokuapp.com/rest/locations/4/",
    "number_of_denizens": 19
}
```

### Details: ``/rest/locations/[id]/``

Sample response:

```json
{
    "name": "chile",
    "url": "http://mbl-history.herokuapp.com/rest/locations/4/",
    "denizens": [
        {
            "first_name": "Miguel",
            "last_name": "Concha",
            "url": "http://mbl-history.herokuapp.com/rest/people/348/",
            "year": [
                1998
            ]
        },
        ...
        {
            "first_name": "Ramon",
            "last_name": "Latorre",
            "url": "http://mbl-history.herokuapp.com/rest/people/37584/",
            "year": [
                1989,
                1990
            ]
        }
    ],
    "number_of_denizens": 19
}
```