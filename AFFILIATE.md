# Amazon affiliate links on the Make page

When the AI names a single missing ingredient, that word or phrase is now a link to an Amazon search for it, tagged with your Associate ID so you earn a commission on anything bought through it. No product database or curation needed — it's always a search link, so it's never a broken or wrong product URL.

## Getting set up

1. Sign up at affiliate-program.amazon.com. You'll need the site URL (mindfulmundane.com) and a bit of info about the traffic/content.
2. Amazon approves accounts up front, but there's a catch worth knowing: you need **3 qualifying sales within 180 days** of signing up, or Amazon closes the account and you'd need to reapply. Low-traffic sites sometimes miss this window, so it's worth a look at whether you have (or expect) enough visitors before/soon after signing up.
3. Once approved, find your tracking ID in the Associates dashboard — it looks like `mindfulkitchen-20`.
4. Open `make.html`, find this line near the top of the `<script>` block:

   ```js
   const AMAZON_ASSOCIATE_TAG = "";
   ```

   Paste your tracking ID between the quotes. That's the only change needed — every missing-ingredient link will start carrying your tag immediately.

## What's already handled

- **Disclosure**: Amazon's operating agreement (and FTC rules) require you to disclose the affiliate relationship. A line already sits below the result card: "As an Amazon Associate, Mindful Kitchen earns from qualifying purchases made through links on this page." No further action needed there.
- **Link attributes**: the links use `rel="nofollow sponsored"` as Amazon's program requires, and open in a new tab so people don't lose their suggestion.
- **Until you have a tag**: the code still generates a working Amazon search link, it just won't carry any affiliate credit — so nothing breaks or looks wrong in the meantime.

## A honest note on how much this earns

Amazon's affiliate commission on grocery/kitchen items is small (often 1-3%), and this only pays out when someone actually clicks through and buys. At hobby-site traffic, expect this to be a nice-to-have, not real income — it's a low-effort way to make the "missing one thing?" moment slightly useful to you without changing the page's feel.
