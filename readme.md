# Free Online Shop Template

Your own little online shop, with no backend, no monthly fee and no fuss.

Think of it like dm2buy, but you can customise way more, because **the whole thing is yours**. The shop is just **2 files** (`index.html` and `products.js`). Fork it, add your products, make it pretty, put it online. Done.

The template is free for life and open source.

**Live demo:** [active_url](https://praxham.github.io/free-online-shop-template/)

<p align="center">
  <img src="https://raw.githubusercontent.com/praxham/free-online-shop-template/main/free-online-shop-template-desktop.png" alt="Shop on desktop" width="78%" />
  <img src="https://raw.githubusercontent.com/praxham/free-online-shop-template/main/free-online-shop-template-mobile.png?v=2" alt="Shop on mobile" width="19%" />
</p>

---

## What you get

- A shop page with all your products in a grid
- A detailed view for each product (`index.html?slug=your-product`)
- UPI payments for buyers in India, using [MivPay](https://miv-pay.vercel.app/)
- PayPal.Me payments for buyers outside India
- Use your Instagram post as a product photo, if you like

## Step 1: Fork it

"Forking" just means making your own copy.

1. Make a free [GitHub](https://github.com) account.
2. Click the **Fork** button at the top of this page.
3. That's it, you now have your own shop to play with.

You can edit files right on GitHub: open a file, click the pencil ✏️, make changes, then click **Commit changes**.

## Step 2: Add your products

Open `products.js`. Each block between `{ }` is one product.

```js
const products = [
  {
    id: 1,
    slug: "canvas-tote-bag",
    name: "Canvas Tote Bag",
    description:
      "Sturdy cotton tote for daily errands. Write more about it here.",
    price: 499,
    image_url: "images/tote.jpg",
  },
  // copy the block above to add more
];
```

| Field            | What it means                                                                       |
| ---------------- | ----------------------------------------------------------------------------------- |
| `id`             | A number, different for each product                                                |
| `slug`           | The product's name in the link. Small letters and dashes, no spaces, must be unique |
| `name`           | What your buyer sees                                                                |
| `description`    | Write a paragraph. The first sentence shows on the product card                     |
| `price`          | Price, numbers only                                                                 |
| `image_url`      | Your photo. Put it in an `images` folder (square photos look best)                  |
| `details`        | Optional. Shows on the detailed view instead of `description`                       |
| `ig_content_url` | Optional. Link to your Instagram post, like `https://www.instagram.com/p/xxxx/`     |

**Don't write ₹ or $ in `price`**, just the number. The currency sign is set in one place, in `index.html`:

```js
const formatPrice = (price) => "₹" + price.toLocaleString("en-IN");
```

Using PayPal? Change `₹` there to your currency sign, such as `$`, and write your prices in that currency.

Don't forget the quotes and commas, one missing comma can leave your shop empty.

**About Instagram photos:** `ig_content_url` shows your post inside the shop. It can break if Instagram changes things or the post is removed or made private, so check it now and then. Only use your own posts, and don't hide Instagram's header or credits, as that may go against Meta's embed rules. A normal photo in `images` is the safest choice.

## Step 3: Add your payment details

Open `index.html` and find `STORE`:

```js
const STORE = {
  upiId: "yourname@bank",
  name: "Your Shop Name",
  contactType: "whatsapp", // "whatsapp" or "email"
  contact: "your number or email",
  paypalMeURL: "https://paypal.me/yourname",
};
```

**You can accept payments with either UPI or PayPal, not both at the same time.**

- **Selling in India?** Fill in `upiId` and `contact`.
- **Selling outside India?** Fill in `paypalMeURL`, and leave `upiId` empty (`""`).
- If `upiId` is filled, the shop uses UPI. PayPal is used only when it's empty.

⚠️ Your shop is public, so anyone can see what you type here, including your UPI ID and phone number. Use ones you're okay sharing.

## Step 4: Make it yours

Open `index.html` and change the shop name, headings, footer and colours.

All the styling is done with **Tailwind CSS**. Instead of writing separate CSS files, you add small class names right on your HTML:

```html
<button class="bg-pink-500 text-white rounded-full px-4 py-2">Buy now</button>
```

Coming from Neocities? You'll love it. Change `pink-500` to `sky-500`, refresh, and see what happens.

📖 Tailwind docs: https://tailwindcss.com/docs

**Product cards:** edit the `<template id="product-card">` block. Restyle all you like, but keep the `img`, `h3 a`, `p`, `span` and `button` tags, the shop fills them in for you.

To preview, just open `index.html` in any browser. You need internet for Tailwind to load.

## Step 5: Put it online

We'd suggest [Netlify](https://www.netlify.com/), which has a free plan that allows shops:

1. Sign up with your GitHub account.
2. Add a new project and pick your forked repo.
3. No build command needed. Deploy!

You'll get a link to share with your buyers. Free plans have usage limits, and hosts can change their rules, so give them a read.

**Why not GitHub Pages?** GitHub doesn't allow using Pages to run an online business or e-commerce site, so please don't host your shop there.

### Want your own domain?

We suggest [Cloudflare](https://www.cloudflare.com/) as a great place to start. A domain costs approx $15 for 1 year (it varies by name and ending, and renews yearly). Add your forked repo to Cloudflare Pages, the same way you'd add it to Netlify, then connect your domain.

### Or host it anywhere

It's just 2 files (plus your photos), so you can host it on any host, free or paid. You can even run it from your own PC and show it to the world using [DuckDNS](https://www.duckdns.org/) or your IPv6 address. For that, your PC has to stay on, and you'll need to set up a web server and your firewall or router carefully, so learn the safety basics first.

## How payments work

### India: UPI with MivPay

When a buyer clicks **Buy now**, MivPay makes a UPI payment link for that product. MivPay is built on top of UPI.

**Please use it responsibly.** It's meant for small shops. Don't use it for:

- amounts over **₹10,000**
- very large or popular shops with **1000+ visitors**

NPCI, who run UPI, have strict rules against misuse. If your shop grows past this, move to a proper payment gateway.

### Outside India: PayPal.Me

Add your PayPal.Me link and buyers can pay you that way. When the PayPal page opens, your shop tab also opens the buyer's email app, so they can reach out to you.

Check that your PayPal account can receive payments for goods from other countries.

## The honest part: there's no backend

That's what makes this so easy. It also means **you do some things by hand:**

- Check every payment in your bank or PayPal app. A screenshot or UTR message is not proof
- Check the amount matches the price, as buyers may be able to change it
- Collect the buyer's address and what they ordered
- Pack, ship and reply to your buyers
- Handle stock, refunds and returns

## Level up: Git, GitHub and VS Code

GitHub is built on **Git**, a version control tool. It keeps track of every change, so you can see what you did and go back if something breaks.

If you're serious about getting the most out of this, we highly suggest learning them. It's relatively simple! You'll be able to:

- try new ideas on a separate **branch** without breaking your main website
- review changes before they go live
- keep different versions of your shop

Learn here: [Git](https://git-scm.com/doc) · [GitHub](https://docs.github.com/en/get-started) · [VS Code](https://code.visualstudio.com/docs) (a code editor)

## Stuck?

- **HTML or JavaScript:** [MDN](https://developer.mozilla.org/)
- **Styling:** [Tailwind docs](https://tailwindcss.com/docs)
- **Community help:** there are Discord and Reddit communities for each of these topics, reach out to them
- **Still stuck?** DM me on Instagram: [@praxham](https://instagram.com/praxham), but only once you've tried everything XD

## More from us

For small businesses:

- **calc2pay:** calc2pay_url
- **MivPay:** https://miv-pay.vercel.app/ Open it in any browser and make a UPI payment link, say for a service you offer.

## Show some love

If you like it, please **star** the repo

And if you can, please donate: [donation_url](https://miv-pay.vercel.app/pay/?pn=pratham%252520patankar&pa=prathampatankar1234%252540oksbi&am=50&tn=Donate&sig=89de595f)

Happy selling!
