<!-- @format -->

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Site Content Admin

The public copy editor is available at `/site-admin`. It stores published content in the configured S3/R2 bucket as `_site-content.json` and requires an admin password.

1. Copy `.env.example` values into `.env.local` for local work, or into the deployment environment.
2. Set `CONTENT_ADMIN_PASSWORD` to a private password containing 6 to 8 characters.
3. Set `CONTENT_ADMIN_SESSION_SECRET` to a separate random secret for production sessions.
4. Open `/admin`, sign in, choose **จัดการเนื้อหาเว็บไซต์**, edit a content group, then select **บันทึกและเผยแพร่**.

The editor uses an HttpOnly, SameSite Strict session cookie that expires after eight hours. Public pages render the saved copy on the server and use cached content that is invalidated when publishing.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
# glorydaysorganizer
