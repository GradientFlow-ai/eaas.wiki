We use NextAuth with Supabase to authenticate users. This involves some ClickOps (i.e. we can't handle it through Terraform, sadface), because GitHub Oauth Applications can't be set with Terraform, and Supabase doesn't have a proper Terraform provider yet. Thus, the inferior medium of documentation!

First, under GradientFlow/settings/developerSettings, find Oauth Apps. We have two, one for production and one for local dev. These supply a Client ID and secret, and allow us to set a Homepage URL and an Authorization callback URL.

For the URLs, NextAuth will direct to GitHub for authentication, and then GH needs to know where to redirect the users. Set the app URL (prod or localhost) as Homepage, and the same but append /api/auth for the authorization callback URL.

That tells GitHub how to handle our users. Second, get the ID and secret, and set them as environmental variables in eaas. They will be passed to the NextAuth Provider.

Once I gave the prod ID/secret to localhost. This did not work, because the callback URL did not match. When it works, the user should see the following screen:

![Screenshot 2023-05-07 at 10 26 20 AM](https://user-images.githubusercontent.com/3118964/236686939-51c7ff4f-39af-4cb7-8ed0-ee6391727af8.png)

Third, we want to save users in our database. Under `prisma/schema.prisma`, we need to pass in a way for Prisma (our ORM) to connect to the database. In turn, we give Prisma to NextAuth so NextAuth knows to use Prisma.

I used Supabase/ourDB/settings/database/connection string, nodejs, and gave it our password. This connection string must be set as an environmental locally and in production. It will look like this: `DATABASE_URL="postgresql://postgres:<DATABASE_PASSWORD>@db.<DATABASE_ID>.supabase.co:5432/postgres"
`. In production, we set it with Terraform.

This connection string may not be correct for security. At any rate that is all there is to it.

You will know there is something wrong if after you click login, the provider screen keeps showing up, with a black background.