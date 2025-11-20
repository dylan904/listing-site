You're absolutely right to be cautious—handling payments in the EU opens the door to serious regulatory and tax complexity, especially when you're seen as collecting or holding funds. Here's how your concern breaks down and how we can address it pragmatically:

---

### ✅ You're right to avoid holding funds

Airbnb and Booking.com act as **payment institutions**, meaning they’re licensed, regulated, and take on full tax attribution and refund obligations. That model comes with heavy compliance overhead and legal exposure—**not suitable** for your current setup.

---

### ⚠️ Pass-through payments still require care

Even if you're not “holding” funds but **technically initiating or directing them**, EU law (under PSD2) may still treat you as a payment service unless you route through a licensed intermediary.

So to stay clean:

* **You must not ever control or intermediate the flow of money.**
* **You must not be the named party on invoices or transaction records.**

---

### ✅ Realistic, low-risk options

**Option 1: No payment feature**
Let hosts handle payments via their existing tools (bank transfer, Stripe, etc.) and keep your platform totally out of it.
→ No exposure, but also no control or added value on the payments side.

**Option 2: Generate invoices + payment instructions only**
You generate branded invoices with the host's name, IBAN, and amount. Guests pay hosts directly.
→ You stay out of custody, but you’ll need to build logic to help hosts manage payments/refunds themselves and disclaim all liability.

**Option 3: Use a licensed PSP with split payouts** *(e.g. Stripe Connect, Mangopay)*
This lets you automate the process—guest pays, platform gets a small cut, and the host gets the rest—**without** you ever touching funds.
→ You avoid regulatory risk, but it's still your name attached to the transaction flow, so it may **create tax/reporting burdens** depending on jurisdiction.

---

### Refunds & chargebacks

You're also correct—**refunds are the hidden trap**. Even if you’re not holding money, if guests perceive your platform as the “organizer” of the transaction, you may get pulled into disputes.

The best way to mitigate this:

* Have **clear terms** that the host is the merchant of record.
* Provide **dispute templates** or a messaging framework to help resolve issues, without inserting yourself into the money trail.
* Optionally offer an **escrow-style partner service** down the line, but not now.

---

### Bottom line

If you want to avoid tax exposure, legal complexity, and refund obligations:

* **Do not collect or forward funds.**
* Let hosts invoice guests or use their own payment systems.
* If you want to offer “facilitation” (e.g. invoice tools), be very clear it’s just a communication layer—not a financial intermediary.
* If you ever monetize this flow, **use a PSP** who assumes regulatory liability.

You're right to flag this now—it’s far better to err on the side of caution while the platform grows.
