This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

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

You can start editing the page by modifying `app/page.js`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Environment Variables

Create a `.env.local` file in the root directory with the following variables:

### Email Configuration (Required)
```env
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password
```

### SMS Configuration (Optional - using Twilio)
```env
TWILIO_ACCOUNT_SID=your-twilio-account-sid
TWILIO_AUTH_TOKEN=your-twilio-auth-token
TWILIO_PHONE_NUMBER=+1234567890  # Your Twilio phone number (must be a number you own in Twilio)
MY_PHONE_NUMBER=+919876543210     # Your mobile number to receive SMS (E.164 format)
```

### Setting up Twilio for SMS

1. Sign up for a [Twilio account](https://www.twilio.com/try-twilio)
2. Get your Account SID and Auth Token from the Twilio Console
3. **Get a Twilio phone number** (this is important - you must purchase/get a phone number from Twilio):
   - Go to Phone Numbers → Manage → Buy a number
   - Select your country and choose a number
   - Free trial accounts get a number for testing
4. Add the credentials to your `.env.local` file

**Important Notes:**
- `TWILIO_PHONE_NUMBER` must be a phone number you own in your Twilio account (not your personal number)
- `MY_PHONE_NUMBER` is your personal mobile number where you want to receive SMS notifications
- Phone numbers should be in E.164 format (e.g., `+1234567890` or `+919876543210`)
- The code automatically formats phone numbers, but ensure they start with `+` and country code
- SMS functionality is optional. If Twilio credentials are not provided, the form will still work and send emails only.

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
