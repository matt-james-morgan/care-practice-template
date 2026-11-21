# Setting up your practice website

This is the list of things we need from you to get your site live. Most of it is sending us your words and photos, and one short account sign-up for the contact form.

## 1. Send us your content

- [ ] **Your name and credentials** as they should appear (e.g. "Jordan Ellis, RN")
- [ ] **Practice name** and the **area you serve** (towns or neighbourhoods)
- [ ] **Phone and email** for patients
- [ ] **Services**: for each one, a name, a sentence or two on what it involves, how long it takes and the price
- [ ] **About you**: a short paragraph, your qualifications and registration (e.g. College of Nurses of Ontario number), years of experience
- [ ] **Hours**, and whether you do home visits
- [ ] **Fees and insurance**: what's covered by benefits plans, whether you direct-bill, payment methods
- [ ] **Common questions** patients ask you, with your answers
- [ ] **2–5 testimonials** with first name and town (ask permission first)
- [ ] **Photos**: a friendly photo of you, plus your workspace or kit if you like. Send the original files (full size, not screenshots or photos sent over WhatsApp/Facebook). Photos taken in daylight, with your phone held sideways, work best.

## 2. Online booking (optional)

If you already use an online booking system (Jane, Cal.com, Calendly, Acuity…), **send us your public booking link** and every "Book" button on the site will go there. If not, the buttons go to the contact form and you book people yourself.

## 3. Get messages from your form (5 minutes)

So that messages from your website land straight in your inbox:

1. Sign up for a free account at [formspree.io](https://formspree.io) **using the email address where you want to receive messages**.
2. Click **+ New Form**, name it "Website", and click **Create Form**.
3. Copy the form's endpoint (it looks like `https://formspree.io/f/abcd1234`) and **send it to us**.
4. After launch, send yourself a test message from the site. The first one asks you to confirm your email.

Skip this and the form still works: it opens the visitor's own email app with the message filled in. That's fine to start with, but some visitors won't finish sending it.

> Health information: the contact form asks only for contact details and a short note. Don't ask patients to send medical details through it.

## 4. Your web address

- [ ] **Already have a domain** (like `yourbusiness.ca`)? Tell us where you bought it (GoDaddy, Namecheap, Squarespace, Google…). We'll send you two records to add, or you can add us as a user on the account.
- [ ] **Don't have one?** Tell us the name you'd like and we'll check it's available. Expect about $15–25 a year.

## 5. After launch

Prices changed, a new service, holidays? Send us the change and we'll update it.

---

## Developer steps

Everything above goes in [`src/site.config.ts`](src/site.config.ts): the endpoint in `formEndpoint`, and the booking link in `bookingUrl`. Photos: put the originals in `/photos`, run `npm run images`, and use the printed paths. Page title and link-preview text: [`index.html`](index.html). Details in [README.md](README.md).

**Before launch, and after every change:** run `npm run check:mobile` and look at the 360px screenshots. It must pass. See the "Phone-width check" section in the README.
