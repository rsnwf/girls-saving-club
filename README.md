# Bloom Together — Girls' Saving Club

A simple responsive savings dashboard for Rahma, Desty, and Yudith.

## Current features
- Pink, floral, mobile-friendly design.
- Rp200,000 monthly goal per member; Rp600,000 combined.
- Starts October 2026 and remains open-ended.
- Monthly contribution entry for each member.
- Automatic totals and planned-progress calculation.
- New month button.
- Browser-local saving as a fallback.

## Deploy with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main**, folder **/(root)**, then Save.
4. After GitHub finishes publishing, the website URL will be shown in the Pages section.

## Important: shared editing
GitHub Pages hosts the website but does not synchronize local browser data. For Rahma, Desty, and Yudith to edit the same records, configure Supabase:

1. Create a Supabase project.
2. In the SQL editor, run:

```sql
create table if not exists public.contributions (
  month text not null,
  member text not null check (member in ('Rahma','Desty','Yudith')),
  amount bigint not null default 0 check (amount >= 0),
  updated_at timestamptz not null default now(),
  primary key (month, member)
);

alter table public.contributions enable row level security;

-- Demo shared-edit mode: anyone with the dashboard URL can read and write.
-- Only enable this for a private, non-sensitive savings club.
create policy "public can read contributions"
on public.contributions for select to anon using (true);

create policy "public can insert contributions"
on public.contributions for insert to anon with check (
  member in ('Rahma','Desty','Yudith') and amount >= 0
);

create policy "public can update contributions"
on public.contributions for update to anon
using (true)
with check (member in ('Rahma','Desty','Yudith') and amount >= 0);
```

3. In `index.html`, fill `SUPABASE_URL` and `SUPABASE_ANON_KEY` in the final script. Use only the project's anon/public key, never the service_role key.
4. Commit and push. All members then use the same Pages link.

## Security note
The demo RLS policies allow anyone with the site and public anon key to read and modify contributions. That may be acceptable for a small informal savings club, but it is not private access control. To restrict access, add Supabase Auth and policies tied to approved user accounts before sharing.
