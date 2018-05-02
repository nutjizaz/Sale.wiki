## 1. API login ต้อง login 2 ครั้ง ถึงจะ login ได้ (นานๆเป็นที)
```
Method:GET
URL:http://venus.nopadol.com:9000/login?usercode=liverbee&password=1234&appid=1
```
* ครั้งแรก
![image](https://github.com/nutjizaz/Sale/blob/master/buglogin1.png)

* ครั้งที่สอง
![image](https://github.com/nutjizaz/Sale/blob/master/buglogin2.png)

## 2. API ประเภทเอกสาร ต้อง get 2 ครั้งข้อมูลถึงจะแสดง (นานๆเป็นที)
```
Method:GET
URL: http://venus.nopadol.com:3000/saleorders/search?access_token=&doc_type=2&keyword= 
```
* ครั้งแรก
![image](https://github.com/nutjizaz/Sale/blob/master/bugdoctype1.png)

* ครั้งที่สอง
![image](https://github.com/nutjizaz/Sale/blob/master/bugdoctype2.png)

## 3. API insert ต้อง insert 2 ครั้งถึงข้อมูลจะเข้า (เป็นตลอดที่ส่งค่า)
```
Method:POST
URL:http://venus.nopadol.com:3000/quotation
Data:{"doc_no":"S01-QHV6104-0020","doc_date":"","cust":{"ar_id":1327094,"ar_code":" A17105","ar_name":"คุณภธิณ ฉายประดิษฐ์","ar_bill_address":"67/105 ม.3  ต.สันกำแพง อ.สันกำแพง จ.เชียงใหม่ 50130","ar_telephone":"081-9571859"},"sale":{"sale_id":90514,"sale_code":"00","sale_name":"นายเสือ"},"ref_no":"","tax_type":1,"tax_rate":7,"credit_day":1,"due_date":"2018/04/28","delivery_day":7,"delivery_date":"2018/05/04","expire_day":7,"expire_date":"2018/05/04","contract_id":0,"is_condition_send":0,"my_description":"555|556","sum_item_amount":2240,"dis_count_word":"0.00","dis_count_amount":0,"after_discount_amount":2240,"before_tax_amount":2093.46,"tax_amount":146.54,"total_amount":2240,"approve_id":0,"project_id":0,"allocate_id":0,"creator_code":"liverBee","create_date_time":"","bill_type":0,"validity":7,"customer_assert":1,"subs":[{"item_id":163151,"item_code":"[P]2102011","item_name":"ครอบมุมลอนเล็ก (ช้าง) 15 องศา สีขาวDMG","wh_code":"S1-A","shelf_code":"-","qty":1,"price":15,"dis_count_word_sub":"0.00","dis_count_amount_sub":0,"unit_code":"แผ่น","item_amount":15,"packing_rate_1":1,"packing_rate_2":1,"item_description":"","line_number":0},{"item_id":643,"item_code":"0201105","item_name":"สีน้ำมัน TOA F-1105 กล. Autumn Rose","wh_code":"S1-A","shelf_code":"-","qty":1,"price":525,"dis_count_word_sub":"0.00","dis_count_amount_sub":0,"unit_code":"แกลลอน","item_amount":525,"packing_rate_1":1,"packing_rate_2":1,"item_description":"","line_number":1},{"item_id":46659,"item_code":"0001777","item_name":"สีสำหรับทาฝ้าเพดาน TOA ชิลด์ วัน E-777 (สีขาว)   ถัง","wh_code":"S1-B","shelf_code":"-","qty":1,"price":1700,"dis_count_word_sub":"0.00","dis_count_amount_sub":0,"unit_code":"ถัง","item_amount":1700,"packing_rate_1":1,"packing_rate_2":1,"item_description":"","line_number":2}]}
```

* ครั้งแรก
![image](https://github.com/nutjizaz/Sale/blob/master/bugsale1.png)

* ครั้งที่สอง
![image](https://github.com/nutjizaz/Sale/blob/master/bugsale2.png)

## 4. ปัญหา อนุมัติใบสั่งขายไม่สำเร็จ is_confirm เท่ากับ 0 ( is_confirm ต้องเท่ากับ 1 )
```
Method:PUT
URL:http://venus.nopadol.com:3000/quotation/approve
Data:{"id":128,"is_confirm":1,"approve_id":2,"approve_code":"liverBee","approve_date_time":""}
```
* รูปประกอบ 1 (ก่อนส่งค่า)
![image](https://github.com/nutjizaz/Sale/blob/master/confirm1.png)

* รูปประกอบ 2 (หลังส่งค่า) (API ดูค่าทั้งหมด ของใบเสนอราคา method:GET URL:http://venus.nopadol.com:3000/saleorders/search?access_token=&doc_type=2&keyword=)
![image](https://github.com/nutjizaz/Sale/blob/master/confirm2.png)

## 5. ปัญหา ยกเลิกใบสั่งขายไม่สำเร็จ is_cancel เท่ากับ 0 ( is_cancel ต้องเท่ากับ 1 )
```
Method:PUT
URL:http://venus.nopadol.com:3000/quotation/approve
Data:{"id":128,"is_cancel":1,"cancel_id":2,"cancel_code":"liverBee","cancel_date_time":""}
```
* รูปประกอบ 1 (ก่อนส่งค่า)
![image](https://github.com/nutjizaz/Sale/blob/master/cancel1.png)

* รูปประกอบ 2 (หลังส่งค่า) (API ดูค่าทั้งหมด ของใบสั่งขาย method:GET URL:http://venus.nopadol.com:3000/saleorders/search?access_token=&doc_type=2&keyword=)
![image](https://github.com/nutjizaz/Sale/blob/master/cancel2.png)
