# Recovery

```bash
systemctl stop node
mv data/application.db data/application.db.bad
node tendermint unsafe-reset-all --keep-addr-book
# restore snapshot, start
```

Lost signer: never restart the old host. New key on standby, edit-validator,
watch double-sign alarms for an epoch.
