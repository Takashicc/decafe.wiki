`pk` = Primary Key  
`ref: >` = Many to one  
`ref: <` = One to many  
`ref: -` = One to one

# Owners Table

```
Table owners {
    id int [pk]
    name varchar(255) [not null]
    created_at timestamp [not null] [default current timestamp]
    updated_at timestamp [not null] [default current timestamp]
    password varchar(72) [not null]
}
```

# Shops Table

```
Table shops {
    id int [pk]
    owner_id [ref: > owners.id, not null]
    name varchar(255) [not null]
    address varchar(255) [not null]
    latitude float [not null]
    longtitude float [not null]
    created_at timestamp [not null] [default current timestamp]
    updated_at timestamp [not null] [default current timestamp]
}
```

# Menus table

```
Table menus {
    id int [pk]
    shop_id [ref: > shops.id, not null]
    name varchar(255)
    price int [not null]
    created_at timestamp [not null] [default current timestamp]
    updated_at timestamp [not null] [default current timestamp]
}
```
