* GET /users/　or POST /users/search ？
```
???
```



* GET /users/:userid
```
{
    "user_id": string,
    "user_name": string,
    "age": num,
    "gender": ENUM,
    "project_id": string,
    "station_name: string,
    "contract_period": string,
}
```

* GET /users/:userid/skilles
```
{
    [
        {
            "project_id": string,
            "project_name": string,
            "project_detail": object
        }
    ]
}
```


* GET /announses
```
{
    [
        {
            'created_at': timestamp,
            'description': string,
            'tag': ENUM
        }
    ]
}
```



* GET /projects
```
```