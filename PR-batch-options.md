## Batch: No batch and Other (an alum's own batch), shown on every garment

**Before merging:** run the migration from mart-mdi/mart-orders PR 3 (`20261210120000_form_batch_options.sql`) in Supabase. Without it, orders with No batch or Other are refused.

### Batch picker

- Choices: PG'24 · PG'25 · PG'26 · **No batch** · **Other**.
- **No batch:** nothing is printed where the batch goes.
- **Other:** a box with `PG'` already filled in. The student types two digits, e.g. 15 for PG'15.
- The heading says **Batch on the front** for the hoodie and **Batch on the back** for the polo, where each is printed.

### The garment shows it

- **Hoodie front (3D and flat photo):**
  - No batch shows the photo without the "Batch of 20XX" print.
  - 2026/2027/2028 show the photos as before.
  - Any other year has its last two digits drawn in the print's own font and ink, e.g. PG'15 → **Batch of 2017**.
  - New files in `public/hoodie3d/`: `s_tex_{black,sage}_front_none.png`, `s_tex_{black,sage}_front_20.png`, `digits.png`. Digit positions are in `s_meta.json` (`yy`).
- **Polo back (3D and drawing):** no PG' emblem for No batch. An alum's batch shows its digits.
- **Navy quarter-zip:** unchanged, since it has no batch print.

### Tests

56 passed. The build passes. Checked in the demo: polo No batch, hoodie No batch, hoodie Other → PG'15 shows Batch of 2017.

### Try it

```bash
npm install
npm run dev:demo
```

Sign in (demo button) → Batch: pick **No batch**, or **Other** and type 15. Admin → theme **Winter Hoodies** → Order to try the hoodie.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01GphYeKwgDMhFwB9qqGbRTB
