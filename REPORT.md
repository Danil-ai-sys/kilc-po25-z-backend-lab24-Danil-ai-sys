# Report, lab 24

**Name: Sobar Danil**
**Group: PO 25-Z**

## PR

- My `speed` PR: https://github.com/Danil-ai-sys/kilc-po25-z-backend-lab24-Danil-ai-sys/pull/1

## Numbers from `python bench.py`

| Request | Before: queries | Before: ms | After selectinload: queries | After selectinload: ms | After index: ms |
|---|---|---|---|---|---|
| `GET /lots?limit=50` | 49 | 21.8 | 2 | 5.7 | 5.0 |
| `GET /lots/1/bids?limit=1000` | 431 | 116.7 | 3 | 32.2 | 23.8 |
| `GET /lots/2/bids` | 22 | 10.1 | 3 | 9.2 | 5.8 |

SQLite plan before the index:

SCAN bids

SQLite plan after the index:

SQLite plan for WHERE bids.lot_id = 1:  SEARCH bids USING INDEX ix_bids_lot_id (lot_id=?)
SCAN = reads every row.  SEARCH ... USING INDEX = jumps straight to the rows.

## Check

Your item list showed 50 items but made fewer than 51 queries even before the fix. Why?

The list made 49 queries for 50 lots because the SQLAlchemy session keeps every object it has already loaded (identity map). When several lots had the same owner, that owner was taken from the session instead of being requested from the database again.

Why not put `index=True` on every column? One sentence.

An index takes space and has to be updated on every insert and change, so it is added only to the columns we search by often, first of all foreign keys.
