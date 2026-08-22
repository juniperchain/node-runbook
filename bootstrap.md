# Bootstrap

1. Harden the host (see ansible-validator)
2. Install binary, verify checksum
3. Restore snapshot, verify hash first
4. Private peers only on the signer, `pex=false`
5. Sync to within 5 blocks of head, then start signing
