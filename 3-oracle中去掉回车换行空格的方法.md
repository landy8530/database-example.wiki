```
UPDATE T_TEST_SQL_LOAD t2 SET t2.email_flag = replace(t2.email_flag,to_char(chr(13)),''); --换行
UPDATE T_TEST_SQL_LOAD t2 SET t2.email_flag = replace(t2.email_flag,to_char(chr(10)),''); --回车
UPDATE T_TEST_SQL_LOAD t2 SET t2.email_flag = trim(t2.email_flag); --空格
```