### 影片列表<a id=film.list></a>
`/api/film/pagelist`
 - name
 - page
 - page_size

```
{
    code: 200,
    message: '', 
    data: {
        count: 228,
        list: [],
    }
}
```

### 影片详情
`/api/film/get`
 - id

```
{
    code: 200,
    message: '', 
    data: {}
}
```

### 影院列表
`/api/cinema/pagelist`
 - name
 - page
 - page_size

```
{
    code: 200,
    message: '', 
    data: {
        count: 10,
        list: [],
    }
}
```

### 影院详情
`/api/cinema/get`
 - id

```
{
    code: 200,
    message: '', 
    data: {
        list: [],
    }
}
```


### 根据影片id获取排片列表
`/api/vote/pagelistbyfilmid`
 - film_id
 - page
 - page_size

```
{
    code: 200,
    message: '', 
    data: {
        count: 228,
        list: [],
    }
}
```

### 获取用户预订的排片列表 （未完成）
`/api/user/votelist`
 - uid

```
{
    code: 200,
    message: '', 
    data: {
        count: 228,
        list: [],
    }
}
```