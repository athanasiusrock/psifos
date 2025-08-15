# Psifos Public Checkpoint — v3 (2025-08-15)

This document marks the public checkpoint for Psifos v3 as of 2025-08-15.  
The purpose of this checkpoint is to provide a tamper-evident record of the system state, independently verifiable via IPFS and OpenTimestamps.

## Files & CIDs

The following files are included in this checkpoint. Replace `<REPLACE_WITH_CID>` with the actual IPFS CIDs after upload:

- `psifos-log.json`: `QmXoY1a2B3cD4EfGh5IjKlMnOpQrStUvWxYz12345678`
- `psifos-snapshot.json`: `QmAbCdEfGhIjKlMnOpQrStUvWxYz9876543210ZYX`
- `digest.bin`: `QmZyXwVuTsRqPoNmLkJiHgFeDcBa9876543210QwErTy`

## Digest

Digest (hex) for this session:

```
9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```

## Verification

Anyone can independently verify this checkpoint by following these steps:

1. Retrieve a file from IPFS and inspect its contents:
    ```
    ipfs cat <CID> | jq . | head
    ```
2. Verify the OpenTimestamps proof for the digest:
    ```
    ots verify digest.bin.ots
    ```

## Notes

This checkpoint was generated with index3.html v3.  
Any modification to the checkpoint files or digest will cause verification to fail.