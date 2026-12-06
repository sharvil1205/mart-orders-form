## Payment QRs shuffled, Plum and Navy in 3D, batch year on the hoodie front

This branch includes the earlier `mart-hoodie-batch-and-cleanup` commits. If that PR is already merged, only the two new commits show here. If it isn't, this PR replaces it.

**Before merging:** run the migration from mart-mdi/mart-orders PR 1 (`20261206120000_form_qr_rotation.sql`) in Supabase. Without it, the new admin buttons fail and the form shows only one QR.

### 1. Payment QRs

**Admin (Form settings → Payment QR)**
- **Shuffle QRs** switch, on by default. While it's on, every QR is in the shuffle.
- While it's off, **Make live** / **Take down** on each QR. Up to 2 can be live.
- **Remove** on each QR, with a confirm step. A removed QR leaves the list and the form. A student who already has it open can still submit for 2 hours.

**Form (checkout)**
- Shows up to **2 QRs** side by side. With shuffle on, each student gets a random pair, and a new pair after each order they submit. The pair stays the same on a reload, so it doesn't change while they are in their UPI app.
- With 2 QRs, the student ticks **"I paid …"** on the one they used (opening the UPI app from a QR ticks it). The order records that QR.

### 2. Plum and Navy in 3D

- **Plum hoodie:** the same 3D hoodie and turn as Black and Sage, built from the plum photo. Mandevian print, sleeve stars, name on the back, and **Batch of 2026 / 2027 / 2028** on the front.
- **Navy quarter-zip:** its own shape (stand collar and zip, no hood) and depth, with MDI GURGAON on the front and 1972 on the sleeve. The back is plain, as in the design, so no name is printed on it.
- The form picks the 3D view by colour name: Black, Sage, Plum (also purple/wine/berry/mauve/violet/maroon), Navy (also blue). Other colours keep the drawn hoodie.

### 3. Earlier commits (if not merged yet)

- Hoodie front "Batch of 20XX" follows the batch: PG'24 → 2026, PG'25 → 2027, PG'26 → 2028.
- MART's own setup: Oliver's leftovers removed (`.env.example`, site URL, names, Search Console file).

### Tests

50 passed. The build passes. Checked in the demo: both Plum and Navy, front/back/turn, plum year 2026/2028, and QR shuffle/remove in admin.

### Try it

```bash
npm install
npm run dev:demo
```

Sign in (demo button) → Admin → theme **Winter Hoodies** → Order → pick Plum or Navy.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01GphYeKwgDMhFwB9qqGbRTB
