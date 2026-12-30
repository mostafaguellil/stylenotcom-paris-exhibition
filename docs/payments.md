# Stripe and SumUp payment setup

In-person card payments for the Style Not Com Paris exhibition, 6–10 July 2026, at 85 rue du Faubourg Saint-Honoré.

Two payment channels were configured for the pop-up:

- **Stripe Terminal** readers at checkout
- **SumUp Tap to Pay** on phones, so staff could take contactless payments without a separate reader

This document records the setup and configuration used for exhibition sales. Account passwords, API keys, and bank details stay out of this repository.

## What visitors could buy

| Item | Notes |
| --- | --- |
| Magnets | €5 each. Proceeds supported IFM Bachelor students. |
| Pochette Surprise | Colette collaboration. Price set at checkout. |
| Caviar Kaspia lunch boxes | Courtyard pop-up. Price set at checkout. |
| Other exhibition items | Charged at the listed exhibition price. |

Magnets were publicly listed at €5. Other item prices were taken from the exhibition price list and entered in Stripe and SumUp at checkout.

## Stripe Terminal

Stripe Terminal handled in-person card and wallet payments on registered readers.

### Account

1. Create or sign in to the Stripe account used for the exhibition.
2. Verify the business in the Dashboard so live payments can be accepted in France.
3. Set the public business name, support details, and statement descriptor so charges are recognisable on customer statements.
4. Add the payout bank account and enable two-factor authentication.
5. Invite checkout staff as team members with the minimum role they need.

Currency for all exhibition charges was EUR.

### Terminal location

Stripe requires every reader to belong to a location. For France, the location address needs the street, city, postal code, and country.

1. Open **Terminal → Locations** in the Stripe Dashboard.
2. Create a location named for the exhibition.
3. Enter the venue address:
   - Line 1: `85 rue du Faubourg Saint-Honoré`
   - City: `Paris`
   - Postal code: `75008`
   - Country: `France`
4. Save the location.

The location address cannot change country later. A new location would be required for a different country.

### Reader registration

Each Stripe Terminal reader was registered to the exhibition location before it could take payments.

**Smart readers** (internet-connected readers such as Stripe Reader S700/S710):

1. Power on the reader and connect it to the venue Wi-Fi.
2. Generate a pairing code on the reader if it is not already shown.
3. In the Dashboard, open **Terminal → Readers → Register reader**.
4. Enter the pairing code, name the reader, and assign it to the exhibition location.
5. Confirm that the reader appears online in the Dashboard.

**Mobile readers** (BBPOS WisePad 3 in France):

1. Charge the reader.
2. Pair it over Bluetooth with the checkout phone or tablet running the Terminal point of sale.
3. Register the reader to the exhibition location during connection.

Give each reader a clear name, for example `Checkout 1` and `Checkout 2`, so payments can be traced during the event.

### Taking payments on Stripe Terminal

Readers need an internet connection. Offline payments were not part of this setup.

On a compatible smart reader, checkout can run in standalone mode without a custom point-of-sale app:

1. In the Dashboard, open the exhibition location settings.
2. Enable **Ready-made apps → Standalone mode**.
3. Reboot the reader.
4. Tap the splash screen, enter the sale amount in euros, and collect the card or wallet payment.
5. Optionally add an internal note so the payment can be matched to the item sold.

On a mobile reader, the paired checkout device starts the payment, and the customer taps, inserts, or swipes on the reader.

After a successful payment:

1. Confirm the amount and item.
2. Offer an email receipt when the customer wants one.
3. Check that the payment appears in the Stripe Dashboard.

### Receipts, refunds, and close of day

- Email receipts can be sent from the reader, the Terminal app, or the Dashboard.
- Refunds can be issued from the reader in standalone mode or from the Dashboard.
- At the end of each exhibition day, match Stripe payments to the sales list and confirm the reader status.
- Payouts follow the Stripe payout schedule for the account.

Stripe Terminal receipts are card-payment confirmations. They are not a substitute for any fiscal sales records required in France.

## SumUp Tap to Pay

SumUp Tap to Pay let staff accept contactless cards and wallets on a phone. Several phones could be configured so more than one person could take payment at the same time.

### Profile

1. Create or sign in to the SumUp Business profile used for the exhibition.
2. Activate the profile with a French mobile number and the SMS confirmation code.
3. Complete identity and business verification.
4. Add the payout bank account.
5. Invite extra staff only if they need their own access. Each Tap to Pay phone still signs in to the exhibition profile.

### Item catalog

Create the exhibition catalog in the SumUp Dashboard so checkout can use item names instead of typed amounts.

1. Open **Catalogue → Articles**.
2. Add each item with its name, price, and applicable French VAT rate.
3. Use €5 for magnets.
4. Enter the exhibition prices for the Pochette Surprise, lunch boxes, and other items.
5. Save the catalog and confirm that the items appear in the SumUp Business app.

If an item price was not known in advance, staff could still enter a custom amount of at least €1.

### Enable Tap to Pay

**iPhone**

1. Use an iPhone XS or later with a current iOS version.
2. Install the SumUp Business app and sign in.
3. Open the profile icon, then **Tap to Pay sur iPhone**.
4. Tap **Configuration** and sign in with the Apple ID for that phone.
5. Leave Tap to Pay enabled for checkout.

**Android**

1. Use a phone or tablet with NFC and Android 11 or later.
2. Install the SumUp Business app and sign in.
3. Open the profile icon, then **Tap to Pay sur Android** under payment methods.
4. Enable Tap to Pay.

Repeat this on every phone that will take payments.

### Taking payments with SumUp

1. Open **Caisse** in the SumUp Business app.
2. Select the catalog item, or enter the amount.
3. Tap **Facturer**, then **Tap to Pay sur iPhone** or **Tap to Pay sur Android**.
4. Ask the customer to hold their card or phone to the device:
   - iPhone: horizontally above the contactless symbol on the screen
   - Android: against the back of the phone
5. If a PIN is requested, let the customer enter it on the phone.
6. Wait for the confirmation screen.
7. Send a receipt by email or SMS when the customer wants one.

### Receipts, refunds, and close of day

- Receipts can be sent after the payment or later from **Ventes**.
- Branding and receipt details can be updated in the SumUp profile.
- Refunds are issued from the original sale in the app or Dashboard.
- At the end of each day, review SumUp sales against the exhibition sales list.
- Payouts follow the SumUp payout schedule for the profile.

## Checkout routine

1. Confirm which payment method the customer wants to use.
2. Charge the item on Stripe Terminal or SumUp Tap to Pay.
3. Wait for a successful confirmation before handing over the item.
4. Offer a receipt.
5. If a payment fails, retry with the same amount or switch to the other payment channel.

Keep the Stripe readers and SumUp phones charged, on the venue network, and signed in before opening each day.

## Official references

- [Stripe Terminal](https://docs.stripe.com/terminal)
- [Stripe Terminal locations](https://docs.stripe.com/terminal/fleet/locations-and-zones)
- [Register Stripe readers](https://docs.stripe.com/terminal/fleet/register-readers)
- [Stripe Terminal ready-made apps](https://docs.stripe.com/terminal/payments/ready-made-apps/get-started)
- [SumUp Tap to Pay](https://www.sumup.com/fr-fr/tap-to-pay/)
- [Configure SumUp Tap to Pay on iPhone](https://help.sumup.com/fr-FR/articles/5voSCZCsETziq2dn2sG8Ud-tap-to-pay-configuration-ios)
- [Configure SumUp Tap to Pay on Android](https://help.sumup.com/fr-FR/articles/SAfPFJIzRd4UlikfsRdu8-tap-to-pay-configuration)
- [SumUp item catalog](https://help.sumup.com/fr-FR/articles/1ZHM8V5zKlAdEriUqiXwHu-catalogue-d-articles)
