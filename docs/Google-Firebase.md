
## Forestore

```
                                  get()
  db.collection()   =====> ColRef -----> QuerySnapshots
                           /\ ||                 ||
                     col() || || doc()           || .docs
                   .parent || || .parent         ||
                           || ||                 \/
                           || \/   get() (QueryDocumentSnapshot)   data()
  collection.doc()  =====> DocRef -----> DocumentSnapshot        ========> {obj}
                                  <=====
                                   .ref
```

## Cloud functions - local

```sh
GOOGLE_APPLICATION_CREDENTIALS=/home/wmh/workspaces/firebase/hunw/hunw-b9da29320702.json
firebase experimental:functions:shell
importAccount({type: 'wallet', name: 'ETH', address: '0x42f844bd520d63e4a7f1490a94deea1737f0a584'}, {params: {uid: 'ZgxIslDiaLbbb5BwOlx2', accountId: 'TfLRRlLTCnl82113IMWy'}})
importAccount({type: 'wallet', name: 'ETH', address: '0x74660414dfae86b196452497a4332bd0e6611e82'}, {params: {uid: 'ZgxIslDiaLbbb5BwOlx2', accountId: 't1'}})
```