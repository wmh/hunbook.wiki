
# dynamodb local

```sh
export DYNAMO_ENDPOINT=http://localhost:8000
./NoSQL\ Workbench-linux-x86_64-3.4.0.AppImage --disable-gpu-sandbox
```

# cli

```sh
aws dynamodb update-item
    --table-name MY_TABLE_NAME
    --key '{"AccountId": {"S": '$accountId'}}'
    --attribute-updates '{"Version": {"Value": {"S": '$desiredVersion'},"Action": "PUT"}}'
    --return-values UPDATED_NEW
    | jq '.Attributes.RuleSetVersion.S'
```


```sh
aws dynamodb get-item \
    --table-name block-data \
    --key '{"user_id": {"S": "17975755"}}' \
    --attributes-to-get "data" \
    | jq '.Attributes.RuleSetVersion.S'
```