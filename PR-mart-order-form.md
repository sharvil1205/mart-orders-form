## Plum and Navy in 3D, delete a payment QR, batch year on the hoodie front

This branch includes the earlier `mart-hoodie-batch-and-cleanup` commits. If that PR is already merged, only the two new commits show here. If it isn't, this PR replaces it. No database change is needed.

### 1. Plum and Navy in 3D

- **Plum hoodie:** the same 3D hoodie and turn as Black and Sage, built from the plum photo. Mandevian print, sleeve stars, name on the back, and **Batch of 2026 / 2027 / 2028** on the front.
- **Navy quarter-zip:** its own shape (stand collar and zip, no hood) and depth, with MDI GURGAON on the front and 1972 on the sleeve. The back is plain, as in the design.
- The form picks the 3D view by colour name: Black, Sage, Plum (also purple/wine/berry/mauve/violet/maroon), Navy (also blue). Other colours keep the drawn hoodie.

### 2. Delete a payment QR (admin)

- Each QR that isn't live has a **Delete** button, with a confirm step.
- To delete the live QR, take it down first. If it was taken down less than 2 hours ago, the confirm warns that students who paid to it and haven't sent the form yet won't be able to send it.
- Form admins could already delete QR rows (row policy), so the database doesn't change. Payments keep their own copy of who was paid.

### 3. Earlier commits (if not merged yet)

- Hoodie front "Batch of 20XX" follows the batch: PG'24 → 2026, PG'25 → 2027, PG'26 → 2028.
- MART's own setup: Oliver's leftovers removed (`.env.example`, site URL, names, Search Console file).

### Tests

47 passed. The build passes. Checked in the demo: Plum and Navy (front, back, turn, plum year 2026/2028) and deleting a QR.

### Try it

```bash
npm install
npm run dev:demo
```

Sign in (demo button) → Admin → theme **Winter Hoodies** → Order → pick Plum or Navy. Admin → Payment QR → Delete.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01GphYeKwgDMhFwB9qqGbRTB
