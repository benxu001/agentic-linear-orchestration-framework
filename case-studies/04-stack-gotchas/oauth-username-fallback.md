# OAuth signups need a `handle_new_user` username fallback

## The trap

If your `profiles` table has a `username NOT NULL` constraint and you
populate it via a `handle_new_user` trigger that reads
`raw_user_meta_data->>'username'`, your OAuth signups will silently
fail at the trigger.

Why: Supabase's `signInWithOAuth` API has no `data` field to forward a
chosen username through the OAuth round trip. First-time Google / Apple
signups land with `raw_user_meta_data` missing `username`. The trigger's
`INSERT INTO profiles (id, username) VALUES (NEW.id, NEW.raw_user_meta_data->>'username')`
violates the NOT NULL constraint, and the entire `auth.users` insert
rolls back. The user sees a generic "sign in failed" with no useful
detail.

## Why the obvious code looks correct

- Email/password signups work fine because the signup form collects
  `username` and passes it through `data: { username }` in
  `signUp({ email, password, options: { data: { ... } } })`.
- The `handle_new_user` trigger, written against email/password flow,
  looks correct: read username from metadata, insert.
- TypeScript doesn't catch this - `raw_user_meta_data` is `jsonb`, so
  the field can validly be missing.
- The bug only fires for OAuth providers that don't forward a custom
  username field. Email/password testing passes; OAuth testing breaks
  on the first try with an unhelpful error.

## The fix

Generate a fallback username in the trigger when
`raw_user_meta_data->>'username'` is null:

```sql
-- migration: handle_new_user_username_fallback.sql
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = public
AS $$
DECLARE
  v_username text;
BEGIN
  v_username := NEW.raw_user_meta_data->>'username';
  IF v_username IS NULL THEN
    v_username := 'user_' || substr(replace(NEW.id::text, '-', ''), 1, 12);
  END IF;
  INSERT INTO public.profiles (id, username) VALUES (NEW.id, v_username);
  RETURN NEW;
END;
$$;
```

Example: a user with id `a1b2c3d4-e5f6-7890-abcd-ef0123456789` gets
username `user_a1b2c3d4e5f6`.

## The contract this creates

The fallback makes OAuth signup work end-to-end, but at the cost of an
ugly default username the user needs a UI to change. Downstream code
needs to be able to detect "is this an auto-generated fallback
username?" - typically to redirect to a `/welcome` flow on first
login.

Detection regex:

```
^user_[0-9a-f]{12}$
```

That distinguishes fallback usernames from real ones (which would be
3-20 chars of `[a-zA-Z0-9_]` per your signup validation rule, and
could theoretically include `user_*` patterns but never with exactly
12 hex chars after the prefix).

The contract has three sides:
- The trigger generates `user_<12 hex>` when metadata has no username.
- The auth middleware (or whatever runs on first authenticated
  request) detects the regex and redirects to `/welcome` if matched.
- The `/welcome` page is a one-step username picker that updates
  `profiles.username` and lets the user continue.

## What NOT to change

- Don't drop the fallback - that re-breaks OAuth signups at the
  trigger.
- Don't change the fallback format (`user_<12 hex>`) without updating
  the detection regex in every consumer in the same PR. The format
  is a contract.
- Don't shrink to fewer than 12 hex chars - collision headroom
  matters. 12 hex chars = 48 bits = ~16M users before birthday
  collision becomes meaningful.
- Don't apply the fallback on the email/password path -
  email/password signups MUST pass a real chosen username; the format
  check on `/signup` (e.g. `^[a-zA-Z0-9_]{3,20}$`) is the
  user-facing enforcement.
- Don't relax `profiles.username` to NULLable - that hides the
  contract and creates a different class of bug ("why does this user
  have no username?").

## Pattern for similar integration contracts

Whenever you have a downstream consumer that depends on a specific
shape of upstream-generated data (a fallback username, an auto-
generated slug, a default avatar URL), write the contract down. The
memory file should specify:

1. The exact format of the generated value.
2. The detection regex / predicate.
3. The contract for changing the format (every consumer updates in
   the same PR).
4. What the user-facing escape hatch is (the `/welcome` flow here).

Without this written down, the next agent will see the auto-generated
value and either treat it as a real user-chosen value (missing the
escape hatch) or try to "fix" it by changing the format (breaking
every consumer that depends on the original shape).
