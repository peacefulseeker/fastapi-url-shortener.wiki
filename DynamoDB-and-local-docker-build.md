`table-create.json`

```json
{
    "AttributeDefinitions": [
        {
            "AttributeName": "ShortPath",
            "AttributeType": "S"
        },
        {
            "AttributeName": "FullUrl",
            "AttributeType": "S"
        }
    ],
    "TableName": "Urls",
    "KeySchema": [
        {
            "AttributeName": "ShortPath",
            "KeyType": "HASH"
        }
    ],
    "TableStatus": "ACTIVE",
    "CreationDateTime": "2024-10-12T08:34:29.986Z",
    "ProvisionedThroughput": {
        "LastIncreaseDateTime": "1970-01-01T00:00:00.000Z",
        "LastDecreaseDateTime": "1970-01-01T00:00:00.000Z",
        "NumberOfDecreasesToday": 0,
        "ReadCapacityUnits": 3,
        "WriteCapacityUnits": 3
    },
    "TableSizeBytes": 0,
    "ItemCount": 0,
    "TableArn": "arn:aws:dynamodb:ddblocal:000000000000:table/Urls",
    "GlobalSecondaryIndexes": [
        {
            "IndexName": "FullUrl-index",
            "KeySchema": [
                {
                    "AttributeName": "FullUrl",
                    "KeyType": "HASH"
                }
            ],
            "Projection": {
                "ProjectionType": "INCLUDE",
                "NonKeyAttributes": [
                    "ExpiresAt"
                ]
            },
            "IndexStatus": "ACTIVE",
            "ProvisionedThroughput": {
                "ReadCapacityUnits": 5,
                "WriteCapacityUnits": 5
            },
            "IndexSizeBytes": 0,
            "ItemCount": 0,
            "IndexArn": "arn:aws:dynamodb:ddblocal:000000000000:table/Urls/index/FullUrl-index"
        }
    ],
    "DeletionProtectionEnabled": false
}
```

`FullUrl-index GSI index`

```
[
    {
        "Create": {
            "IndexName": "FullUrl-index",
            "KeySchema": [
                {
                    "AttributeName": "FullUrl",
                    "KeyType": "HASH"
                }
            ],
            "Projection": {
                "ProjectionType": "INCLUDE",
                "NonKeyAttributes": [
                    "ExpiresAt"
                ]
            },
            "ProvisionedThroughput": {
                "ReadCapacityUnits": 5,
                "WriteCapacityUnits": 5
            }
        }
    }
]


`delete FullUrl-index`
```
[
    {
        "Delete": {
            "IndexName": "FullUrl-index"
        }
    }
]

```


```
aws dynamodb update-table --endpoint-url http://localhost:7654 \
    --table-name Urls \
    --attribute-definitions AttributeName=FullUrl,AttributeType=S \
    --global-secondary-index-updates file://.vscode/gsi-create.json

aws dynamodb update-table --endpoint-url http://localhost:7654 \
    --table-name Urls \
    --global-secondary-index-updates file://.vscode/gsi-delete.json
```


```

docker build . -t web
# run app
docker run --rm -p 8080:8080 \
    --network fastapi-url-shortener_default \
    -e DDB_ENDPOINT_URL=http://ddb:8000 \
    -e AWS_CLOUDFRONT_DOMAIN=d1nvb8emsymmvr.cloudfront.net \
    -e FRONTEND_ASSETS_VERSION=202410231214_d6a4128 \
    web

# shell
docker run --name web --rm -it \
    --network fastapi-url-shortener_default \
    -e DDB_ENDPOINT_URL=http://ddb:8000 \
    -e AWS_CLOUDFRONT_DOMAIN=d1nvb8emsymmvr.cloudfront.net \
    -e FRONTEND_ASSETS_VERSION=202410231214_d6a4128 \
    web bash
```

```