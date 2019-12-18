Commands:

Import: `./bin/ori_api`
Re-process: `kafka-consumer-groups --bootstrap-server="<server without http but with port>" --command-config kafka.props --group ori_api --topic ori-delta --reset-offsets --execute --to-datetime "2019-10-01T01:00:00.000Z"`
Cleanup: `./bin/ori_api --clean-old-versions`
