API ทั้งหมดของ Sale
## API Login
```	
Url: http://venus.nopadol.com:9000/path
Path : /login?usercode=56163&password=liverbee24&appid=1
Method : GET
Data : {
    "status": "success",
    "data": {
        "id": 2,
        "usercode": "liverBee",
        "username": "เอกชัย จันต๊ะไพร",
        "password": "1234",
        "usercctivestatus": 1,
        "roleid": 4,
        "rolecode": "Leader",
        "rolename": "Leader",
        "appid": 1,
        "appcode": "SmartSale",
        "appname": "Smart Sale",
        "menu": [
            {
                "menuid": 1,
                "menucode": "Quotation",
                "menuname": "ใบเสนอราคา",
                "permissionid": 186,
                "is_create": 1,
                "is_update": 1,
                "is_read": 1,
                "is_delete": 1
            },
            {
                "menuid": 2,
                "menucode": "SaleOrder",
                "menuname": "ใบสั่งขาย",
                "permissionid": 187,
                "is_create": 1,
                "is_update": 1,
                "is_read": 1,
                "is_delete": 1
            },
            {
                "menuid": 9,
                "menucode": "ReserveOrder",
                "menuname": "ใบสั่งจอง",
                "permissionid": 188,
                "is_create": 1,
                "is_update": 1,
                "is_read": 1,
                "is_delete": 1
            }
        ]
    }
}
```