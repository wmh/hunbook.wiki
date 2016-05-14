
## Direct Response

```conf
location ~* ./some/path/end$ {
   default_type application/json;
   return 200 '{"Status":0}';
}

location ~* ./another/path/.*$ {
   default_type application/json;
   return 200 '{"Status":0}';
}
```
