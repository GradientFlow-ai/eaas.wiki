[This is what happens](https://stackoverflow.com/questions/67551593/supabase-client-permission-denied-for-schema-public) if you run `prisma db push`, apparently. The permissions get completely borked.

Also Supabase has now removed all superuser permissions, so you can't override or fix it.

This was hard to diagnose because login still worked, along with a query function (`match_documents` to find nearest embeddings). Note, only run `prisma migrate dev` or `deploy`!