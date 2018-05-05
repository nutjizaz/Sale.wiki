## API Login
```	
Url: http://venus.nopadol.com:9000/path
Path : /login?usercode=56163&password=liverbee24&appid=1
Method : GET
Response : {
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

## API ค้นหาใบเสนอราคาทั้งหมด
```	
Url: http://venus.nopadol.com
Path : :3000/quotations/search?access_token=&doc_type=1&keyword=
Method : GET
Response : {
   {
    "status": "success",
    "data": [
        {
            "id": 230,
            "doc_no": "S01-QHV6104-0042",
            "doc_date": "2018-05-02T00:00:00Z",
            "bill_type": 0,
            "cust": {
                "ar_id": 0,
                "ar_code": " A17105",
                "ar_name": "คุณภธิณ ฉายประดิษฐ์",
                "ar_bill_address": "67/105 ม.3  ต.สันกำแพง อ.สันกำแพง จ.เชียงใหม่ 50130",
                "ar_telephone": "081-9571859"
            },
            "sale": {
                "sale_id": 90514,
                "sale_code": "00",
                "sale_name": "นายเสือ"
            },
            "depart_code": "",
            "ref_no": "",
            "tax_type": 1,
            "is_confirm": 1,
            "bill_status": 0,
            "credit_day": 0,
            "expire_day": 0,
            "delivery_day": 0,
            "validity": 0,
            "customer_assert": 0,
            "assert_status": 0,
            "contract_id": 0,
            "contract_code": "",
            "is_condition_send": 0,
            "my_description": "555|556",
            "sum_item_amount": 2240,
            "dis_count_word": "0.00",
            "dis_count_amount": 0,
            "after_discount_amount": 2240,
            "before_tax_amount": 2093.46,
            "tax_amount": 146.54,
            "total_amount": 2240,
            "net_amount": 0,
            "tax_rate": 0,
            "approve_id": 0,
            "approve_code": "",
            "approve_date_time": "",
            "project_id": 0,
            "project_code": "",
            "allocate_id": 0,
            "allocate_code": "",
            "is_cancel": 0,
            "job_id": "",
            "creator_id": 0,
            "creator_code": "",
            "create_date_time": "",
            "editor_id": 0,
            "editor_code": "",
            "edit_date_time": "",
            "subs": [
                {
                    "id": 614,
                    "quotation_id": 230,
                    "doc_no": "S01-QHV6104-0042",
                    "doc_date": "2018-05-02T00:00:00Z",
                    "ar_id": 0,
                    "sale_id": 90514,
                    "item_id": 643,
                    "item_code": "0201105",
                    "item_name": "สีน้ำมัน TOA F-1105 กล. Autumn Rose",
                    "wh_code": "S1-A",
                    "shelf_code": "-",
                    "qty": 1,
                    "remain_qty": 1,
                    "price": 525,
                    "dis_count_word_sub": "0.00",
                    "unit_code": "แกลลอน",
                    "item_amount": 525,
                    "is_cancel": 0,
                    "packing_rate_1": 0,
                    "packing_rate_2": 0,
                    "line_number": 1
                },
                { .... }
                }
                    ]
              },
          }    
```
## API ค้นหาใบสั่งขายทั้งหมด
```
Url: http://venus.nopadol.com
Path : :3000/saleorders/search?access_token=&doc_type=1&keyword=
Method : GET
Response : {
    "status": "success",
    "data": [
        {
            "id": 130,
            "doc_no": "S01-SHV6105-0002",
            "doc_date": "2018-05-03T00:00:00Z",
            "bill_type": 0,
            "tax_type": 1,
            "cust": {
                "ar_id": 0,
                "ar_code": " A17105",
                "ar_name": "คุณภธิณ ฉายประดิษฐ์",
                "ar_bill_address": "",
                "ar_telephone": "081-9571859"
            },
            "sale": {
                "sale_id": 0,
                "sale_code": "00",
                "sale_name": "นายเสือ"
            },
            "depart_code": "",
            "credit_day": 0,
            "due_date": "",
            "delivery_day": 0,
            "delivery_date": "",
            "tax_rate": 0,
            "is_confirm": 0,
            "my_description": "yhhyt|hythyth",
            "bill_status": 0,
            "so_status": 0,
            "holding_status": 0,
            "sum_of_item_amount": 0,
            "discount_word": "",
            "discount_amount": 0,
            "after_discount_amount": 0,
            "before_tax_amount": 0,
            "tax_amount": 0,
            "total_amount": 189,
            "net_amount": 0,
            "is_cancel": 0,
            "is_condition_send": 0,
            "job_id": "",
            "creator_id": 0,
            "creator_code": "",
            "creator_date_time": "",
            "editor_id": 0,
            "editor_code": "",
            "editor_date_time": "",
            "cancel_id": 0,
            "cancel_code": "",
            "cancel_date_time": "",
            "confirm_id": 0,
            "confirm_code": "",
            "confirm_date_time": "",
            "subs": [
                {
                    "id": 0,
                    "sale_order_id": 130,
                    "doc_no": "S01-SHV6105-0002",
                    "doc_date": "2018-05-03T00:00:00Z",
                    "ar_id": 0,
                    "sale_id": 0,
                    "depart_code": "",
                    "item_id": 55,
                    "item_code": "0000259",
                    "bar_code": "",
                    "item_name": "ไฟเบอร์ตัดกระเบื้อง SUPER FLEX 7\"",
                    "wh_code": "",
                    "shelf_code": "",
                    "qty": 1,
                    "remain_qty": 1,
                    "unit_code": "แผ่น",
                    "price": 95,
                    "discount_word_sub": "",
                    "discount_amount_sub": 0,
                    "amount": 95,
                    "net_amount": 0,
                    "home_amount": 0,
                    "item_description": "",
                    "ref_no": "",
                    "q_id": 0,
                    "is_cancel": 0,
                    "packing_rate_1": 1,
                    "packing_rate_2": 1,
                    "ref_line_number": 0,
                    "line_number": 0
                },
                { ....... }
            ]
        },
```

## API Gen หัวเอกสารใบเสนอราคา
```	
Url: http://venus.nopadol.com:3000/
Path : /docno?table_code=QT&bill_type=0
Method : GET
Response : {
    "status": "success",
    "data": {
        "id": 0,
        "branch_id": 1,
        "table_code": "QT",
        "bill_type": 0,
        "header": "QHV",
        "use_year": 1,
        "use_month": 1,
        "use_day": 1,
        "use_dash": 1,
        "format_number": 4,
        "active_status": 1,
        "new_doc_no": "S01-QHV6105-0043"
    }
}
```

## API ค้นหาลูกค้า (แสดง 5)
```	
Url: http://venus.nopadol.com:3000/
Path : customers?access_token=&keyword=
Method : GET
Response : {
    "status": "success",
    "data": [
        {
            "id": 1327402,
            "ar_code": " A17114",
            "ar_name": "คุณคุณจักรินทร์ แสงโสภา",
            "address": "299/171 ม.6 ต.สันผักหวาน อ.หางดง จ.เชียงใหม่่ 50230",
            "ar_telephone": "099-3733444",
            "credit_day": 1,
            "limit_amount": 1,
            "balance_amount": 1,
            "debt_amount": 0,
            "point": 0,
            "img_profile": "",
            "person_type": 0,
            "activeStatus": 0
        },
       { ....... }
    ]
}
```

## API ค้นหาพนักงาน (แสดงมาทั้งหมด)
```	
Url: http://venus.nopadol.com:3000/
Path : customers?access_token=&keyword=
Method : GET
Response : {
    "status": "success",
    "data": [
        {
            "id": 90514,
            "sale_code": "00",
            "sale_name": "นายเสือ",
            "sale_telephone": "",
            "profit_center": "S01",
            "img_profile": ""
        },
        {
            "id": 90544,
            "sale_code": "10001",
            "sale_name": "ประเสริฐ อุ่นศิริ",
            "sale_telephone": "",
            "profit_center": "S01",
            "img_profile": ""
        },
        {
            "id": 90548,
            "sale_code": "17001",
            "sale_name": "สุนฮง บุญมากทรัพย์",
            "sale_telephone": "",
            "profit_center": "S01",
            "img_profile": ""
        },
        { .... }
    ]
}
```

## API ค้นหาสินค้า (แสดงมาทั้งหมด)
```	
Url: http://venus.nopadol.com:8000/
Path : items?access_token=&bill_type=-1&ar_code=0&isCon=undefined&vatType=0&keyword=t
Method : GET
Response : {
    "status": "success",
    "data": [
        {
            "id": 17305,
            "item_code": "0000117",
            "item_name": "ไส้กรองน้ำ AMETEK CP1 Cellulose Poly*2ชิ้น",
            "unit_code": "แพ็ค",
            "stock_qty": 0,
            "stock_list": [
                {
                    "qty": 0,
                    "unit_code": "",
                    "wh_code": "",
                    "shelf_code": ""
                }
            ],
            "units": [
                {
                    "unit_id": 265,
                    "unit_code": "แพ็ค",
                    "unit_name": "แพ็ค",
                    "packing_rate": 1,
                    "price": 580
                }
            ],
            "so_qty": 0,
            "ro_qty": 0,
            "po_qty": 0,
            "my_grade": "-",
            "comm": 0,
            "img_profile": "",
            "price_list": [
                {
                    "sale_type": 0,
                    "unit": "แพ็ค",
                    "tax_type": 1,
                    "sale_price_1": 580,
                    "sale_price_2": 596,
                    "sale_price_3": 0,
                    "sale_price_4": 0,
                    "transport_type": 0,
                    "from_qty": 1,
                    "to_qty": 99999
                },
                {
                    "sale_type": 1,
                    "unit": "แพ็ค",
                    "tax_type": 1,
                    "sale_price_1": 596,
                    "sale_price_2": 596,
                    "sale_price_3": 0,
                    "sale_price_4": 0,
                    "transport_type": 0,
                    "from_qty": 1,
                    "to_qty": 99999
                },
                {
                    "sale_type": 0,
                    "unit": "แพ็ค",
                    "tax_type": 1,
                    "sale_price_1": 580,
                    "sale_price_2": 596,
                    "sale_price_3": 0,
                    "sale_price_4": 0,
                    "transport_type": 1,
                    "from_qty": 1,
                    "to_qty": 99999
                },
                {
                    "sale_type": 1,
                    "unit": "แพ็ค",
                    "tax_type": 1,
                    "sale_price_1": 596,
                    "sale_price_2": 596,
                    "sale_price_3": 0,
                    "sale_price_4": 0,
                    "transport_type": 1,
                    "from_qty": 1,
                    "to_qty": 99999
                }
            ],
    ]
}
```

## API เพิ่มใบเสนอราคา
```	
Url: http://venus.nopadol.com:3000
Path : /quotation
Method : POST
Payload : {  
   "doc_no":"S01-QHV6104-0043",
   "doc_date":"",
   "cust":{  
      "ar_id":1327094,
      "ar_code":" A17105",
      "ar_name":"คุณภธิณ ฉายประดิษฐ์",
      "ar_bill_address":"67/105 ม.3  ต.สันกำแพง อ.สันกำแพง จ.เชียงใหม่ 50130",
      "ar_telephone":"081-9571859"
   },
   "sale":{  
      "sale_id":90514,
      "sale_code":"00",
      "sale_name":"นายเสือ"
   },
   "ref_no":"",
   "tax_type":1,
   "tax_rate":7,
   "credit_day":1,
   "due_date":"2018/04/28",
   "delivery_day":7,
   "delivery_date":"2018/05/04",
   "expire_day":7,
   "expire_date":"2018/05/04",
   "contract_id":0,
   "is_condition_send":0,
   "my_description":"555|556",
   "sum_item_amount":2240,
   "dis_count_word":"0.00",
   "dis_count_amount":0,
   "after_discount_amount":2240,
   "before_tax_amount":2093.46,
   "tax_amount":146.54,
   "total_amount":2240,
   "approve_id":0,
   "project_id":0,
   "allocate_id":0,
   "creator_code":"liverBee",
   "create_date_time":"",
   "bill_type":0,
   "validity":7,
   "customer_assert":1,
   "subs":[  
      {  
         "item_id":163151,
         "item_code":"[P]2102011",
         "item_name":"ครอบมุมลอนเล็ก (ช้าง) 15 องศา สีขาวDMG",
         "wh_code":"S1-A",
         "shelf_code":"-",
         "qty":1,
         "price":15,
         "dis_count_word_sub":"0.00",
         "dis_count_amount_sub":0,
         "unit_code":"แผ่น",
         "item_amount":15,
         "packing_rate_1":1,
         "packing_rate_2":1,
         "item_description":"",
         "line_number":0
      },
      {  
         "item_id":643,
         "item_code":"0201105",
         "item_name":"สีน้ำมัน TOA F-1105 กล. Autumn Rose",
         "wh_code":"S1-A",
         "shelf_code":"-",
         "qty":1,
         "price":525,
         "dis_count_word_sub":"0.00",
         "dis_count_amount_sub":0,
         "unit_code":"แกลลอน",
         "item_amount":525,
         "packing_rate_1":1,
         "packing_rate_2":1,
         "item_description":"",
         "line_number":1
      },
      {  
         "item_id":46659,
         "item_code":"0001777",
         "item_name":"สีสำหรับทาฝ้าเพดาน TOA ชิลด์ วัน E-777 (สีขาว)   ถัง",
         "wh_code":"S1-B",
         "shelf_code":"-",
         "qty":1,
         "price":1700,
         "dis_count_word_sub":"0.00",
         "dis_count_amount_sub":0,
         "unit_code":"ถัง",
         "item_amount":1700,
         "packing_rate_1":1,
         "packing_rate_2":1,
         "item_description":"",
         "line_number":2
      }
   ]
}
Response :  {
    "status": "success",
    "data": "S01-QHV6104-0045"
}
```

## API แก้ไขใบเสนอราคา
```	
Url: http://venus.nopadol.com:3000
Path : /quotation
Method : PUT
Payload : {  
   "doc_no":"S01-QHV6104-0043",
   "doc_date":"",
   "cust":{  
      "ar_id":1327094,
      "ar_code":" A17105",
      "ar_name":"คุณภธิณ ฉายประดิษฐ์",
      "ar_bill_address":"67/105 ม.3  ต.สันกำแพง อ.สันกำแพง จ.เชียงใหม่ 50130",
      "ar_telephone":"081-9571859"
   },
   "sale":{  
      "sale_id":90514,
      "sale_code":"00",
      "sale_name":"นายเสือ"
   },
   "ref_no":"",
   "tax_type":1,
   "tax_rate":7,
   "credit_day":1,
   "due_date":"2018/04/28",
   "delivery_day":7,
   "delivery_date":"2018/05/04",
   "expire_day":7,
   "expire_date":"2018/05/04",
   "contract_id":0,
   "is_condition_send":0,
   "my_description":"555|556",
   "sum_item_amount":2240,
   "dis_count_word":"0.00",
   "dis_count_amount":0,
   "after_discount_amount":2240,
   "before_tax_amount":2093.46,
   "tax_amount":146.54,
   "total_amount":2240,
   "approve_id":0,
   "project_id":0,
   "allocate_id":0,
   "creator_code":"liverBee",
   "create_date_time":"",
   "bill_type":0,
   "validity":7,
   "customer_assert":1,
   "subs":[  
      {  
         "item_id":163151,
         "item_code":"[P]2102011",
         "item_name":"ครอบมุมลอนเล็ก (ช้าง) 15 องศา สีขาวDMG",
         "wh_code":"S1-A",
         "shelf_code":"-",
         "qty":1,
         "price":15,
         "dis_count_word_sub":"0.00",
         "dis_count_amount_sub":0,
         "unit_code":"แผ่น",
         "item_amount":15,
         "packing_rate_1":1,
         "packing_rate_2":1,
         "item_description":"",
         "line_number":0
      },
      {  
         "item_id":643,
         "item_code":"0201105",
         "item_name":"สีน้ำมัน TOA F-1105 กล. Autumn Rose",
         "wh_code":"S1-A",
         "shelf_code":"-",
         "qty":1,
         "price":525,
         "dis_count_word_sub":"0.00",
         "dis_count_amount_sub":0,
         "unit_code":"แกลลอน",
         "item_amount":525,
         "packing_rate_1":1,
         "packing_rate_2":1,
         "item_description":"",
         "line_number":1
      },
      {  
         "item_id":46659,
         "item_code":"0001777",
         "item_name":"สีสำหรับทาฝ้าเพดาน TOA ชิลด์ วัน E-777 (สีขาว)   ถัง",
         "wh_code":"S1-B",
         "shelf_code":"-",
         "qty":1,
         "price":1700,
         "dis_count_word_sub":"0.00",
         "dis_count_amount_sub":0,
         "unit_code":"ถัง",
         "item_amount":1700,
         "packing_rate_1":1,
         "packing_rate_2":1,
         "item_description":"",
         "line_number":2
      }
   ]
}
Response :  {
    "status": "success",
    "data": "S01-QHV6104-0043"
}
```
## API ยกเลิกใบเสนอราคา

```
Url: http://venus.nopadol.com:3000
Path : /quotation/cancel
Method : PUT
Payload : {"id":248,"is_cancel":1,"cancel_id":2,"cancel_code":"liverBee","cancel_date_time":""}
Response : {
    "status": "success",
    "data": "Cancel is complete"
}
``` 

## API อนุมัติใบเสนอราคา

```
Url: http://venus.nopadol.com:3000
Path : /quotation/approve
Method : PUT
Payload : {"id":246,"is_confirm":1,"approve_id":2,"approve_code":"liverBee","approve_date_time":""}
Response : {
    "status": "success",
    "data": ""
}
```

## API รายละเอียดของใบเสนอราคา

```
Url: http://venus.nopadol.com:3000
Path : /quotation?access_token=&doc_no=S01-QHV6105-0010
Method : GET
Response : {
    "status": "success",
    "data": {
        "id": 244,
        "doc_no": "S01-QHV6105-0010",
        "doc_date": "2018-05-04T00:00:00Z",
        "bill_type": 0,
        "cust": {
            "ar_id": 1327094,
            "ar_code": " A17105",
            "ar_name": "คุณภธิณ ฉายประดิษฐ์",
            "ar_bill_address": "67/105 ม.3  ต.สันกำแพง อ.สันกำแพง จ.เชียงใหม่ 50130",
            "ar_telephone": "081-9571859"
        },
        "sale": {
            "sale_id": 90514,
            "sale_code": "00",
            "sale_name": "นายเสือ"
        },
        "depart_code": "",
        "ref_no": "",
        "tax_type": 1,
        "is_confirm": 0,
        "bill_status": 0,
        "credit_day": 1,
        "due_date": "2018-04-28T00:00:00Z",
        "expire_day": 7,
        "expire_date": "2018-05-04T00:00:00Z",
        "delivery_day": 7,
        "delivery_date": "2018-05-04T00:00:00Z",
        "validity": 7,
        "customer_assert": 1,
        "assert_status": 0,
        "contract_id": 0,
        "contract_code": "",
        "is_condition_send": 0,
        "my_description": "555|556",
        "sum_item_amount": 2240,
        "dis_count_word": "0.00",
        "dis_count_amount": 0,
        "after_discount_amount": 2240,
        "before_tax_amount": 2093.46,
        "tax_amount": 146.54,
        "total_amount": 2240,
        "net_amount": 0,
        "tax_rate": 0,
        "approve_id": 0,
        "approve_code": "",
        "approve_date_time": "",
        "project_id": 0,
        "project_code": "",
        "allocate_id": 0,
        "allocate_code": "",
        "is_cancel": 0,
        "job_id": "",
        "creator_id": 0,
        "creator_code": "",
        "create_date_time": "",
        "editor_id": 0,
        "editor_code": "",
        "edit_date_time": "",
        "subs": [
            {
                "id": 697,
                "quotation_id": 244,
                "doc_no": "S01-QHV6105-0010",
                "doc_date": "2018-05-04T00:00:00Z",
                "ar_id": 1327094,
                "sale_id": 90514,
                "item_id": 643,
                "item_code": "0201105",
                "item_name": "สีน้ำมัน TOA F-1105 กล. Autumn Rose",
                "wh_code": "S1-A",
                "shelf_code": "-",
                "qty": 1,
                "remain_qty": 1,
                "price": 525,
                "dis_count_word_sub": "0.00",
                "unit_code": "แกลลอน",
                "item_amount": 525,
                "is_cancel": 0,
                "packing_rate_1": 0,
                "packing_rate_2": 0,
                "line_number": 1
            },
            {
                "id": 698,
                "quotation_id": 244,
                "doc_no": "S01-QHV6105-0010",
                "doc_date": "2018-05-04T00:00:00Z",
                "ar_id": 1327094,
                "sale_id": 90514,
                "item_id": 46659,
                "item_code": "0001777",
                "item_name": "สีสำหรับทาฝ้าเพดาน TOA ชิลด์ วัน E-777 (สีขาว)   ถัง",
                "wh_code": "S1-B",
                "shelf_code": "-",
                "qty": 1,
                "remain_qty": 1,
                "price": 1700,
                "dis_count_word_sub": "0.00",
                "unit_code": "ถัง",
                "item_amount": 1700,
                "is_cancel": 0,
                "packing_rate_1": 0,
                "packing_rate_2": 0,
                "line_number": 2
            },
            {
                "id": 696,
                "quotation_id": 244,
                "doc_no": "S01-QHV6105-0010",
                "doc_date": "2018-05-04T00:00:00Z",
                "ar_id": 1327094,
                "sale_id": 90514,
                "item_id": 163151,
                "item_code": "[P]2102011",
                "item_name": "ครอบมุมลอนเล็ก (ช้าง) 15 องศา สีขาวDMG",
                "wh_code": "S1-A",
                "shelf_code": "-",
                "qty": 1,
                "remain_qty": 1,
                "price": 15,
                "dis_count_word_sub": "0.00",
                "unit_code": "แผ่น",
                "item_amount": 15,
                "is_cancel": 0,
                "packing_rate_1": 0,
                "packing_rate_2": 0,
                "line_number": 0
            }
        ]
    }
}
```
## API แสดงรายละเอียดของสินค้า

```
Url: http://venus.nopadol.com:8000
Path : /item?access_token=&bill_type=-1&ar_code=0&isCon=undefined&vatType=0&keyword=[P]2102011
Method : GET
Response : {
    "status": "success",
    "data": {
        "id": 163151,
        "item_code": "[P]2102011",
        "item_name": "ครอบมุมลอนเล็ก (ช้าง) 15 องศา สีขาวDMG",
        "unit_code": "แผ่น",
        "stock_qty": 2,
        "stock_list": [
            {
                "qty": 5,
                "unit_code": "แผ่น",
                "wh_code": "S1-A",
                "shelf_code": "-"
            }
        ],
        "units": [
            {
                "unit_id": 4627563,
                "unit_code": "แผ่น",
                "unit_name": "แผ่น",
                "packing_rate": 1,
                "price": 15
            }
        ],
        "so_qty": 0,
        "ro_qty": 0,
        "po_qty": 0,
        "my_grade": "-",
        "comm": 0,
        "img_profile": "",
        "price_list": [
            {
                "sale_type": 0,
                "unit": "แผ่น",
                "tax_type": 1,
                "sale_price_1": 15,
                "sale_price_2": 15,
                "sale_price_3": 0,
                "sale_price_4": 0,
                "transport_type": 0,
                "from_qty": 1,
                "to_qty": 99999
            },
            {
                "sale_type": 1,
                "unit": "แผ่น",
                "tax_type": 1,
                "sale_price_1": 15,
                "sale_price_2": 15,
                "sale_price_3": 0,
                "sale_price_4": 0,
                "transport_type": 0,
                "from_qty": 1,
                "to_qty": 99999
            },
            {
                "sale_type": 0,
                "unit": "แผ่น",
                "tax_type": 1,
                "sale_price_1": 15,
                "sale_price_2": 15,
                "sale_price_3": 0,
                "sale_price_4": 0,
                "transport_type": 1,
                "from_qty": 1,
                "to_qty": 99999
            },
            {
                "sale_type": 1,
                "unit": "แผ่น",
                "tax_type": 1,
                "sale_price_1": 15,
                "sale_price_2": 15,
                "sale_price_3": 0,
                "sale_price_4": 0,
                "transport_type": 1,
                "from_qty": 1,
                "to_qty": 99999
            }
        ],
        "tax_type": "1",
        "weight": 0
    }
}
```

## API เพิ่มใบสั่งขาย

```
Url: http://venus.nopadol.com:3000
Path : saleorder
Method : POST
Payload : {  
   "doc_no":"S01-SHV6105-0304",
   "doc_date":"2018-05-05T00:00:00Z",
   "bill_type":0,
   "tax_type":1,
   "cust":{  
      "ar_id":1327094,
      "ar_code":" A17105",
      "ar_name":"คุณภธิณ ฉายประดิษฐ์",
      "ar_bill_address":"67/105 ม.3  ต.สันกำแพง อ.สันกำแพง จ.เชียงใหม่ 50130",
      "ar_telephone":"081-9571859"
   },
   "sale":{  
      "sale_id":90514,
      "sale_code":"00",
      "sale_name":"นายเสือ"
   },
   "depart_code":"",
   "credit_day":1,
   "due_date":"2018-04-28T00:00:00Z",
   "delivery_day":7,
   "delivery_date":"2018-05-04T00:00:00Z",
   "tax_rate":7,
   "is_confirm":0,
   "my_description":"555|556",
   "bill_status":0,
   "so_status":1,
   "holding_status":0,
   "sum_of_item_amount":540,
   "discount_word":"0.00",
   "discount_amount":0,
   "after_discount_amount":540,
   "before_tax_amount":504.67,
   "tax_amount":35.33,
   "total_amount":540,
   "net_amount":540,
   "is_cancel":0,
   "is_condition_send":0,
   "job_id":"",
   "creator_id":0,
   "creator_code":"",
   "creator_date_time":"2018-05-05T01:50:51Z",
   "editor_id":0,
   "editor_code":"",
   "editor_date_time":"",
   "cancel_id":0,
   "cancel_code":"",
   "cancel_date_time":"",
   "confirm_id":0,
   "confirm_code":"",
   "confirm_date_time":"",
   "subs":[  
      {  
         "id":0,
         "sale_order_id":133,
         "doc_no":"S01-SHV6105-0303",
         "doc_date":"2018-05-05T00:00:00Z",
         "ar_id":1327094,
         "sale_id":90514,
         "depart_code":"",
         "item_id":643,
         "item_code":"0201105",
         "bar_code":"0201105",
         "item_name":"สีน้ำมัน TOA F-1105 กล. Autumn Rose",
         "wh_code":"",
         "shelf_code":"",
         "qty":1,
         "remain_qty":1,
         "unit_code":"แกลลอน",
         "price":525,
         "discount_word_sub":"0.00",
         "discount_amount_sub":0,
         "amount":525,
         "net_amount":525,
         "home_amount":525,
         "item_description":"",
         "ref_no":"S01-QHV6105-0017",
         "q_id":251,
         "is_cancel":0,
         "packing_rate_1":1,
         "packing_rate_2":1,
         "ref_line_number":1,
         "line_number":0
      },
      {  
         "id":0,
         "sale_order_id":133,
         "doc_no":"S01-SHV6105-0303",
         "doc_date":"2018-05-05T00:00:00Z",
         "ar_id":1327094,
         "sale_id":90514,
         "depart_code":"",
         "item_id":163151,
         "item_code":"[P]2102011",
         "bar_code":"[P]2102011",
         "item_name":"ครอบมุมลอนเล็ก (ช้าง) 15 องศา สีขาวDMG",
         "wh_code":"",
         "shelf_code":"",
         "qty":1,
         "remain_qty":1,
         "unit_code":"แผ่น",
         "price":15,
         "discount_word_sub":"0.00",
         "discount_amount_sub":0,
         "amount":15,
         "net_amount":15,
         "home_amount":15,
         "item_description":"",
         "ref_no":"S01-QHV6105-0017",
         "q_id":251,
         "is_cancel":0,
         "packing_rate_1":1,
         "packing_rate_2":1,
         "ref_line_number":0,
         "line_number":1
      }
   ]
}
Response : {
    "status": "success",
    "data": "S01-SHV6105-0304"
}
```
## API รายละเอียดของใบสั่งขาย
```	
Url: http://venus.nopadol.com:3000/
Path : /saleorders/search?access_token=&doc_type=1&keyword=S01-SHV6105-0304
Method : GET
Response : {
    "status": "success",
    "data": {
    "status": "success",
    "data": [
        {
            "id": 136,
            "doc_no": "S01-SHV6105-0304",
            "doc_date": "2018-05-05T00:00:00Z",
            "bill_type": 0,
            "tax_type": 1,
            "cust": {
                "ar_id": 1327094,
                "ar_code": " A17105",
                "ar_name": "คุณภธิณ ฉายประดิษฐ์",
                "ar_bill_address": "67/105 ม.3  ต.สันกำแพง อ.สันกำแพง จ.เชียงใหม่ 50130",
                "ar_telephone": "081-9571859"
            },
            "sale": {
                "sale_id": 90514,
                "sale_code": "00",
                "sale_name": "นายเสือ"
            },
            "depart_code": "",
            "credit_day": 0,
            "due_date": "",
            "delivery_day": 0,
            "delivery_date": "",
            "tax_rate": 0,
            "is_confirm": 0,
            "my_description": "555|556",
            "bill_status": 0,
            "so_status": 0,
            "holding_status": 0,
            "sum_of_item_amount": 0,
            "discount_word": "",
            "discount_amount": 0,
            "after_discount_amount": 0,
            "before_tax_amount": 0,
            "tax_amount": 0,
            "total_amount": 540,
            "net_amount": 0,
            "is_cancel": 0,
            "is_condition_send": 0,
            "job_id": "",
            "creator_id": 0,
            "creator_code": "",
            "creator_date_time": "",
            "editor_id": 0,
            "editor_code": "",
            "editor_date_time": "",
            "cancel_id": 0,
            "cancel_code": "",
            "cancel_date_time": "",
            "confirm_id": 0,
            "confirm_code": "",
            "confirm_date_time": "",
            "subs": [
                {
                    "id": 0,
                    "sale_order_id": 136,
                    "doc_no": "S01-SHV6105-0304",
                    "doc_date": "2018-05-05T00:00:00Z",
                    "ar_id": 1327094,
                    "sale_id": 90514,
                    "depart_code": "",
                    "item_id": 643,
                    "item_code": "0201105",
                    "bar_code": "0201105",
                    "item_name": "สีน้ำมัน TOA F-1105 กล. Autumn Rose",
                    "wh_code": "",
                    "shelf_code": "",
                    "qty": 1,
                    "remain_qty": 1,
                    "unit_code": "แกลลอน",
                    "price": 525,
                    "discount_word_sub": "0.00",
                    "discount_amount_sub": 0,
                    "amount": 525,
                    "net_amount": 0,
                    "home_amount": 0,
                    "item_description": "",
                    "ref_no": "S01-QHV6105-0017",
                    "q_id": 0,
                    "is_cancel": 0,
                    "packing_rate_1": 1,
                    "packing_rate_2": 1,
                    "ref_line_number": 1,
                    "line_number": 0
                },
                {
                    "id": 0,
                    "sale_order_id": 136,
                    "doc_no": "S01-SHV6105-0304",
                    "doc_date": "2018-05-05T00:00:00Z",
                    "ar_id": 1327094,
                    "sale_id": 90514,
                    "depart_code": "",
                    "item_id": 163151,
                    "item_code": "[P]2102011",
                    "bar_code": "[P]2102011",
                    "item_name": "ครอบมุมลอนเล็ก (ช้าง) 15 องศา สีขาวDMG",
                    "wh_code": "",
                    "shelf_code": "",
                    "qty": 1,
                    "remain_qty": 1,
                    "unit_code": "แผ่น",
                    "price": 15,
                    "discount_word_sub": "0.00",
                    "discount_amount_sub": 0,
                    "amount": 15,
                    "net_amount": 0,
                    "home_amount": 0,
                    "item_description": "",
                    "ref_no": "S01-QHV6105-0017",
                    "q_id": 0,
                    "is_cancel": 0,
                    "packing_rate_1": 1,
                    "packing_rate_2": 1,
                    "ref_line_number": 0,
                    "line_number": 1
                }
            ]
        }
    ]
}
```
## API แก้ไขใบสั่งขาย
```	
Url: http://venus.nopadol.com:3000
Path : /saleorder
Method : PUT
Payload : {  
   "id":80,
   "doc_no":"S01-SHV6010-0003",
   "doc_date":"2017-10-19T00:00:00.000Z",
   "bill_type":0,
   "tax_type":1,
   "cust":{  
      "ar_code":"56163",
      "ar_name":"คุณเอกชัย  จันต๊ะไพร",
      "ar_telephone":"082-6298210"
   },
   "sale":{  
      "sale_code":"41054",
      "sale_name":"สาธิต โฉมวัฒนา"
   },
   "depart_code":"",
   "credit_day":0,
   "due_date":"2017/10/19",
   "delivery_day":1,
   "delivery_date":"2017/10/19",
   "tax_rate":7,
   "is_confirm":0,
   "my_description":"trd",
   "bill_status":0,
   "so_status":1,
   "holding_status":0,
   "sum_of_item_amount":100,
   "discount_word":"0.00",
   "discount_amount":0,
   "after_discount_amount":100,
   "before_tax_amount":93.46,
   "tax_amount":6.54,
   "total_amount":100,
   "net_amount":100,
   "is_cancel":0,
   "is_condition_send":0,
   "creator_id":0,
   "creator_code":"",
   "subs":[  
      {  
         "item_id":1708,
         "item_code":"2120250",
         "bar_code":"",
         "item_name":"น้ำยาเชื่อมท่อ PVC 250 กรัม",
         "wh_code":"S1-B",
         "shelf_code":"-",
         "qty":1,
         "remain_qty":1,
         "unit_code":"กล่อง",
         "price":100,
         "discount_amount_sub":0,
         "amount":100,
         "net_amount":100,
         "home_amount":100,
         "item_description":"",
         "q_id":0,
         "is_cancel":0,
         "packing_rate_1":20,
         "packing_rate_2":1,
         "ref_line_number":0,
         "line_number":0
      }
   ]
}
Response :  {
    "status": "success",
    "data": ""
}
``` 

## API Transfer จาก ใบเสนอราคา ไป ใบสั่งขาย
```	
Url: http://venus.nopadol.com:3000
Path : /quotation/genso?access_token=&so_status=1&doc_no=S01-QHV6105-0013
Method : GET
Response :  {
    "status": "success",
    "data": "S01-SHV6105-0306"
}
```