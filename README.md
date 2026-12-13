# Emily Smith Tutoring: website guide

This folder holds a complete, single page website for Emily Smith Tutoring. Everything lives in one file, `index.html`, with the styles and the booking system built in. There is no server, database or build step: open the file in a browser to see it, and upload the folder to publish it.

## What is in this folder

| File | What it is |
| --- | --- |
| `index.html` | The whole website: content, styles and the booking calendar |
| `images/emily-photo.png` | Placeholder portrait (600 x 800 pixels). Swap for a real photo |
| `images/og-image.png` | The preview picture shown when the link is shared on Facebook, WhatsApp and so on (1200 x 630) |
| `images/logo.svg` | The logo wordmark, for Canva, letterheads and social profiles |
| `images/favicon.svg` | The little star icon shown in the browser tab |

## 1. Filling in the placeholders

Anything Emily still needs to confirm is highlighted on the page with a **dashed yellow box** and the word `PLACEHOLDER`. In the code each one looks like this:

```html
<span class="ph">[PLACEHOLDER: date of training]</span>
```

To fill one in, open `index.html` in a text editor (Notepad, TextEdit in plain text mode, or the free VS Code), search for `PLACEHOLDER`, and replace the whole `<span class="ph">...</span>` with the real wording. For example:

```html
Latest training: <span class="ph">[PLACEHOLDER: date]</span>.
```

becomes

```html
Latest training: March 2026.
```

Search for `class="ph"` at the end to check none are left.

### Placeholders to fill

- DBS Update Service (yes or no), shown in the trust strip and safeguarding section
- Date of latest safeguarding training
- Paediatric first aid certificate and date
- Insurance provider (public liability and professional indemnity)
- Phonics scheme(s) used (What I teach, Phonics card)
- Maximum group size (currently 4)
- Prices for each card and the block of 6 discount (currently 10%)
- Payment method (for example bank transfer before each session)
- Cancellation notice (currently 24 hours) and the late cancellation charge
- Where sessions happen and travel radius (FAQ and booking form)
- Whether Year 3 to 4 is offered
- Reply time (currently 24 hours)
- Business email address
- The three example reviews (replace with real ones, with the family's permission)
- Privacy notice details: form provider, how long data is kept, ICO registration number, link to full policies

## 2. Changing prices

Prices appear in two places:

1. **The price cards** (search for `id="prices"`). Replace each `[£: suggested ...]` placeholder with the real price, for example `£32`.
2. **The booking calendar summary**, which reads from the `CONFIG` block near the bottom of the file (search for `const CONFIG`):

```js
oneToOne: { lengthMinutes: 45, price: 32, longerOption: { lengthMinutes: 60, price: 40 } },
group:    { lengthMinutes: 60, pricePerChild: 16, maxChildren: 4 },
```

When the prices are final, also change `pricesConfirmed: false` to `pricesConfirmed: true`. That removes the "to be confirmed" highlight from the booking summary.

## 3. Availability, days off and booked slots

All in the `CONFIG` block:

- **`availability`**: one line per day, Monday to Sunday, with the time windows Emily is free (24 hour clock). The calendar works out the start times automatically from the session length plus `bufferMinutes`. For example a window of `15:45` to `18:30` gives 45 minute sessions at 3:45pm, 4:45pm and 5:45pm. Use `[]` for a day off. To add pre-school mornings:

  ```js
  monday: [{ from: "09:30", to: "11:30" }, { from: "15:45", to: "18:30" }],
  ```

- **`blockedDates`**: holidays and days off. A single day is `"2027-02-16"`, a range is `{ from: "2027-04-05", to: "2027-04-16" }`.
- **`bookedSlots`**: once a slot is taken, add it here so nobody else can request it, for example `"2027-01-11 15:45"`.
- **`minNoticeHours`**: how much notice is needed (24 by default).
- **`weeksAhead`**: how far ahead families can request (8 by default).
- **`locations`**: the location choices in the form. Change `confirmed: false` to `true` once decided, or delete a line to remove that choice.
- **`confirmWithin`**: the reply time quoted in the messages ("24 hours").

Remember that every booking is a **request**. Nothing is confirmed until Emily replies.

## 4. Getting requests by email (Web3Forms)

Out of the box, pressing "Send my request" opens the family's own email app with everything filled in, addressed to `contactEmail`. That works, but some people do not have an email app set up, so connecting a free form service is better.

1. Change `contactEmail` in `CONFIG` to Emily's real business email.
2. Go to [web3forms.com](https://web3forms.com), enter that email address and press "Create Access Key". The key arrives by email.
3. Paste it into `CONFIG`:

   ```js
   web3formsKey: "paste-the-key-here",
   ```

4. Save, publish, and send a test request. Each request arrives as an email with all the details and a subject such as "Booking request: One-to-one session, Monday, 11 January 2027 at 3:45pm". Pressing reply goes straight to the parent.

The quick question form uses the same settings. The free Web3Forms plan is plenty for a small tutoring business. The access key is safe to have in a public page: it can only send to Emily's own inbox.

## 5. Swapping the photo

1. Choose a warm, well lit photo, ideally portrait shape (3 by 4), with Emily smiling and looking at the camera. No children's faces unless parents have given written permission.
2. Resize it to about 600 x 800 pixels (Canva or squoosh.app work well) and keep it under 200 KB.
3. Save it as `images/emily-photo.png` (replacing the placeholder), or save it as `emily-photo.jpg` and change `images/emily-photo.png` to `images/emily-photo.jpg` in `index.html`.
4. Check the `alt` text describes the photo.

To update the social sharing picture, replace `images/og-image.png` with a 1200 x 630 design (the Canva steps are in the Design Brief).

## 6. Publishing on GitHub Pages (free)

1. Sign in to GitHub and create a new **public** repository, for example `chrisbratt12-art/emily-smith-tutoring`.
2. Press "uploading an existing file" and drag in `index.html`, `README.md` and the whole `images` folder. Press "Commit changes".
3. Go to **Settings**, then **Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and press Save.
4. After a minute or two the site is live at `https://chrisbratt12-art.github.io/emily-smith-tutoring/`.
5. To make changes later, edit `index.html` on GitHub (pencil icon) or upload a new copy. The site updates automatically.

**Custom domain (optional, roughly £10 a year):** buy a name such as `emilysmithtutoring.co.uk`, then in **Settings**, **Pages**, **Custom domain**, enter it and follow GitHub's instructions to add the DNS records at the domain company. Tick **Enforce HTTPS** once it appears. Afterwards change the `og:image` line in `index.html` to the full address, for example `https://emilysmithtutoring.co.uk/images/og-image.png`, so link previews show the picture everywhere.

## 7. Upgrading to Cal.com or Calendly later

When bookings grow, a scheduling tool can stop double bookings, sync with Emily's phone calendar, send reminders and take deposits.

1. Create a free account at [cal.com](https://cal.com) or [calendly.com](https://calendly.com) and connect Emily's Google or Apple calendar.
2. Set up event types to match the site: Free introductory chat (15 minutes), One-to-one (45 and 60 minutes), Small group (60 minutes), with the same weekly hours and buffer time.
3. Either:
   - **Simplest:** change the "Book a free chat" and "Request a session" buttons to link to the booking page, for example `href="https://cal.com/your-name/free-chat"`, or
   - **Embedded:** paste the provider's inline embed code into the booking section in place of the `<div id="booking-flow">` block, keeping the quick question form.
4. Keep the plain English note that sessions are confirmed by Emily if she wants to approve each booking (both tools have a "requires confirmation" setting).

## 8. Checklist before going live

- [ ] All `PLACEHOLDER` highlights filled in or removed
- [ ] Real photo added
- [ ] `contactEmail` and `web3formsKey` set, and a test request received
- [ ] Prices set in both places, and `pricesConfirmed: true`
- [ ] Availability and holidays checked
- [ ] Privacy notice, safeguarding policy and terms finished (see the business plan checklist)
- [ ] Example reviews replaced or the reviews section hidden until real ones arrive
- [ ] Site checked on a phone
