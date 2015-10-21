| Item | UUID | Data |
|----------|-------------|------|
| service | 0xFA40  | |
| cmd      | 0xFA43   | Starting Sync: 0x02 |
| data     | 0xFA45   | Starting Frame: [11, number of pack(2), 0, 0,0] </br>  Package Frame: [12, b1, b2, b3, b4] </br>  Sync Ends: [13, 0, 0, 0, 0] |

```
struct
{
     uint32 utc_date;//since 0 hrs, 0 minutes, 0 seconds on 1 January 2000 UTC
     uint32  steps;
}
```