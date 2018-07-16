### Basic information

The name of a Sira 2.0 configuration file is ".sirarc", which by default is a hidden file on Windows platform. 

### Format

JSON

### Layout by exmaple
```
{
    "credential": {
        "cookie": "JSESSIONID=193E0EDA4BC6A4F8D1586CC6F21A03AA",
        "username": "admin"
    },
    "query_field": {
        "issue_default": [
            "assignee",
            "reporter",
            "priority",
            "status",
            "labels",
            "fixVersions",
            "summary"
        ],
        "project_default": [
            "name",
            "key",
            "lead"
        ],
        "board_default": [
            "id",
            "name"
        ]
    },
    "query_mode": {
        "issue_default": "mine",
        "project_default": "",
        "board_default": ""
    },
    "verbose": "False"
}
```