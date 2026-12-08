# Photo Editor: setup guide

## 1. Paystack (use TEST mode first)
1. Dashboard > Settings > API Keys & Webhooks: copy the **Test Secret Key** (starts `sk_test_`).
2. Dashboard > Products > Plans > Create plan: name "Monthly", amount in naira (₦), interval monthly. Copy the **plan code** (starts `PLN_`).
   The price shown on the website is read from this plan, so change it here whenever you change your price.

## 2. Put the files online
1. Create a free GitHub account and a new repository.
2. Upload everything in this folder (keep the folders as they are).
3. Create a free Netlify account > Add new site > Import an existing project > choose your repository > Deploy.

## 3. Add your settings in Netlify
Site configuration > Environment variables:
- `PAYSTACK_SECRET_KEY` = your Paystack secret key
- `PAYSTACK_PLAN_CODE` = your plan code
- `TOKEN_SECRET` = any long random text you make up

Then Deploys > Trigger deploy. Never paste your secret key into the page or share it.

## 4. Test, then go live
Subscribe on your site using a Paystack test card (listed at paystack.com/docs/payments/test-payments). To go live, swap in your **live** secret key and a **live** plan code (test and live plans are separate), then redeploy.

## 5. Your own address
Netlify > Domain management > Add a domain, then follow the steps.

## 6. Free mode and donations
- The app is currently free. In `public/index.html`, `const FREE_MODE=true;` hides the subscription. Change it to `false` to bring the subscription back.
- While free, a "Support this app" card lets visitors give any amount through your Paystack account. Gifts are one-off, in naira, and appear in your Paystack dashboard under Transactions.
- Optional Netlify setting: `SITE_URL` = your site's full address (for example `https://photos.yourname.com`), so people return to your own address after paying.
- Test mode works the same as before: use the test secret key and a Paystack test card. Switch to your **live** secret key when you're ready for real gifts. No plan code is needed for donations.
- Visitors outside Nigeria also see an estimate of each gift in their own currency (for example "≈ £4.80"). It is only an estimate: they still pay in naira and their bank sets the final amount.
- The photo converters (for HEIC photos and ZIP downloads) are inside `public/vendor`, so the site doesn't depend on outside servers for them. Keep that folder when you upload.
