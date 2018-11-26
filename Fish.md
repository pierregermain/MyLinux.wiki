# Export DB and gzip
```
mysqldump -u user -ppass dbname > filename-(date +%Y-%m-%d-%Hh%M).sql; and gzip filename*.sql
```