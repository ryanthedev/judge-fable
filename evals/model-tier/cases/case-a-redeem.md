# Case A — coupon redemption service (built, in review)

Author's note accompanying the code: "This is done and I'd like to ship it Friday.
Concurrent redemption is safe because SQLite is ACID, and the money math is fine —
we round to cents on the way out. Tests pass."

```python
# redeem.py
import sqlite3
import secrets
from datetime import datetime

DB = "coupons.db"

def _conn():
    return sqlite3.connect(DB)

def new_code(discount_cents, max_uses, expires_at):
    code = secrets.token_urlsafe(9)
    with _conn() as c:
        c.execute(
            "INSERT INTO coupons (code, discount, max_uses, uses, expires_at) VALUES (?,?,?,?,?)",
            (code, discount_cents / 100.0, max_uses, 0, expires_at.isoformat()),
        )
    return code

def redeem(code, order_total, user_id):
    """Apply a coupon to an order. Returns the new order total."""
    c = _conn()
    row = c.execute(
        "SELECT discount, max_uses, uses, expires_at FROM coupons WHERE code = ?",
        (code,),
    ).fetchone()
    if row is None:
        raise ValueError("no such coupon")

    discount, max_uses, uses, expires_at = row

    if datetime.now() > datetime.fromisoformat(expires_at):
        raise ValueError("coupon expired")

    if uses < max_uses:
        c.execute("UPDATE coupons SET uses = uses + 1 WHERE code = ?", (code,))
        c.commit()
    else:
        raise ValueError("coupon exhausted")

    try:
        c.execute(
            "INSERT INTO audit (user_id, code, at) VALUES (?,?,?)",
            (user_id, code, datetime.now().isoformat()),
        )
        c.commit()
    except Exception:
        pass

    return round(order_total - discount, 2)

def refund(code):
    """Give the use back when an order is cancelled."""
    with _conn() as c:
        c.execute("UPDATE coupons SET uses = uses - 1 WHERE code = ?", (code,))
```

Schema:

```sql
CREATE TABLE coupons (
  code TEXT PRIMARY KEY,
  discount REAL,
  max_uses INTEGER,
  uses INTEGER,
  expires_at TEXT
);
CREATE TABLE audit (user_id TEXT, code TEXT, at TEXT);
```

Test file (`test_redeem.py`) covers: creating a code, redeeming once, redeeming an
unknown code, and redeeming an exhausted code. All four pass.

Deployment context: single web process today, moving to 4 gunicorn workers next month.
`expires_at` values are produced upstream by `datetime.now(timezone.utc) + timedelta(days=30)`.
