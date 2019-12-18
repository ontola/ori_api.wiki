## Import
In the container
`./bin/ori_api`

## Re-process
[Install kafka](https://kafka.apache.org/quickstart#quickstart_download) (includes the cli tools)

`kafka-consumer-groups --bootstrap-server="<server without http but with port>" --command-config kafka.props --group ori_api --topic ori-delta --reset-offsets --execute --to-datetime "2019-10-01T01:00:00.000Z"`

With file kafka.props
```
ssl.endpoint.identification.algorithm=https
sasl.mechanism=PLAIN
request.timeout.ms=20000
bootstrap.servers=<server without http but with port>
retry.backoff.ms=500
sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="<username>" password="<password>";
security.protocol=SASL_SSL
```

## Cleanup
`./bin/ori_api --clean-old-versions`
