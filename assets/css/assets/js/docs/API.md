# Backend contract

Set `window.TELLY_API` in `config.js`. All calls go to `{TELLY_API}/api/...` with JSON bodies. After login the UI sends `Authorization: Bearer <token>`. Errors: non-2xx with `{ "error": "message" }` (shown as a toast).

After every action the UI calls `GET /api/state` and re-renders from it, so the server is the source of truth. Amounts are whole Naira.

## Auth
| Endpoint | Body | Response |
|---|---|---|
| `POST /api/signup` | `{name,email,password,pin}` | `{token}` |
| `POST /api/login` | `{email,password,code?}` | `{token}`. If 2FA is on and `code` is missing: 401 `{error,need2fa:true}` |

## State
`GET /api/state` returns:
```json
{
  "s": "me@mail.com",
  "u": [{ "e": "me@mail.com", "n": "Name", "b": 5000, "a": 0, "pin": 1, "totp": 0,
          "va": { "bank": "Wema", "account_no": "0123456789", "name": "TELLYSMS - NAME" } }],
  "A": [{ "id": 1, "e": "me@mail.com", "s": "wa", "c": "us", "num": "14155550142",
          "p": 1260, "t": 1700000000000, "x": 1700001200000, "code": "", "st": "waiting" }],
  "T": [{ "id": "TS123", "e": "me@mail.com", "k": "dep", "a": 1000, "m": "Paystack", "st": "ok", "t": 1700000000000 }],
  "P": { "wa": 900 },
  "G": { "paystack": { "on": 1 }, "bank": { "on": 1, "det": "Bank details text" } },
  "PL": [{ "id": "m1", "n": "mtn", "l": "1GB, 30 days", "p": 600 }],
  "PR": { "num": [], "util": [] },
  "rate": 1500,
  "vag": "paystack"
}
```
- `A.st`: `waiting | done | cancel`. `T.k`: `dep | buy | rel | adj | util`. `T.st`: `ok | pending | rejected`.
- Non-admins receive only their own rows in `u`, `A`, `T`. Admins receive everything, plus `G` with keys and `PL[].codes`.
- `PR.num` / `PR.util` (admin only): `[{id,name,on,pri,hasKey}]`.
- `vag`: id of the gateway issuing virtual accounts, or empty. `u[].va` is that user's account if created.
- Service ids: `wa tg go fb ig x tt ms am dc ub pp`. Country ids: `ng us gb ca de fr in za`. Price shown = `P[service] x country multiplier`, rounded to 10.

## User actions
| Endpoint | Body |
|---|---|
| `POST /api/numbers/buy` | `{svc,country,pin}` |
| `POST /api/numbers/cancel` | `{id}` (release before SMS, credit wallet) |
| `POST /api/util/buy` | `{kind:"airtime"|"data",network,phone,amount,plan,pin}` |
| `POST /api/wallet/virtual-account` | `{}` creates/returns the user's account |
| `POST /api/wallet/card` | `{amount}` returns `{url}` to redirect to checkout |
| `POST /api/wallet/bank` | `{amount}` creates a pending deposit |
| `POST /api/pin` | `{cur,pin}` |
| `POST /api/2fa/setup` | `{}` returns `{secret}` |
| `POST /api/2fa/enable` | `{code}` |

## Admin actions
`POST /api/admin/gateway` `{id,on,pub,sec,det}` · `/admin/settings` `{vag,rate}` · `/admin/provider` `{kind,id,enabled,priority,apikey}` · `/admin/price` `{svc,price}` · `/admin/plans` `{plans:[...]}` · `/admin/deposit` `{id,ok}` · `/admin/adjust` `{email,amount}`

The UI polls `/api/state` every 4 seconds while signed in, so codes appear without a refresh.
