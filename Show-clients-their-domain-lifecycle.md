<!-- Generated from src/docs by scripts/build-wiki.py. Edit the source, not this page. -->

# Show clients their domain lifecycle

A domain's page shows where the domain is between registration and deletion. It shows when it expires, what happens at the registry after that, and what renewing costs at each stage. Clients see whether their domain still resolves and can renew it from the timeline. Administrators see the same timeline on the client's domain tab.

## What you need

- A Gateway SRS domain in a zone with a lifecycle configured at the registry, such as co.za. Zones without one show no timeline.
- A renewal price for the extension in **Configuration → System Settings → Domain Pricing**, in each currency your clients use.
- For clients to renew after the expiry date: a grace period and a redemption grace period set for the extension in WHMCS (step 2).
- A client area theme that prints `$hookOutput` on the domain details page. The stock WHMCS themes do.

## What clients and administrators see

- **Clients:** a **Domain lifecycle** section under the domain overview, in **My Domains → Manage Domain**.
- **Administrators:** a **Domain lifecycle** row on the client's **Domains** tab.

The view has three parts:

1. **A summary.** It says whether the domain is in the zone and resolves today, and when that changes. For example: *In zone — the domain resolves* and *Leaves the zone on …*. Once the domain is out of the zone, it says what it costs to put it back.
2. **The auto-renew line.** It follows the domain's WHMCS **Auto Renew** setting. With auto-renew on, WHMCS invoices the renewal before the expiry date; the timeline applies only if that invoice isn't paid.
3. **The timeline.** It shows the registered period, then each stage the registry applies after expiry, ending with the deletion date. For co.za those stages are the grace period, suspended and the redemption period. Each stage shows:
   - how long it lasts and when it starts
   - whether the domain is in the zone
   - whether the domain can be renewed or must be restored
   - what the client pays

The stages and dates come from the registry's policy for the zone, so they match what Gateway SRS will do.

## 1. Check the renewal prices

The timeline shows the price the client pays in WHMCS, never your Gateway SRS cost. It prices a renewal the same way the WHMCS domain renewal page does:

| On the timeline | Where WHMCS takes it from |
| --- | --- |
| **Renew at …** | The extension's renewal price in **Domain Pricing**, in the client's currency and client group, for the shortest period you offer. A period longer than one year is named, for example *for 2 years*. |
| **incl. … grace fee** | From the day after the expiry date, until the extension's grace period ends. |
| **incl. … redemption fee** | During the extension's redemption grace period. The grace fee is added as well. |
| **Not renewable online** | After both periods. WHMCS no longer offers the renewal, so the client is told to contact support. |

Fees are set in your default currency and converted to the client's currency. If you [sync your price list](Sync-your-price-list), the renewal prices are already filled in.

## 2. Match the WHMCS grace and redemption periods to the registry

WHMCS has its own grace period and redemption grace period for each extension. They decide how long after the expiry date a client can still renew online. By default WHMCS uses 0 days of grace for .za extensions and no redemption period, so co.za clients see **Not renewable online** from the day after the expiry date.

To let clients renew online for as long as the registry allows:

1. Open a co.za domain's page in the admin area and look at its **Domain lifecycle** row. For each stage after the expiry date, note how long it lasts and what the registry allows. The ⓘ next to the stage name says *It can still be renewed*, *It can be restored* or *It can no longer be renewed*.
2. Go to **Configuration → System Settings → Domain Pricing** and open the extension's grace and redemption settings.
3. Set the **grace period** to the total days of the stages that can still be renewed, less one day. WHMCS counts the expiry date itself as a registered day.
4. Set the **redemption grace period** to the length of the stage that can be restored.
5. Enter a fee for each period, or `0` to charge only the renewal price.
6. Save, then reload the domain's page. The stages after the expiry date now show prices.

If grace and redemption fees are turned off on the **Domains** tab of **General Settings**, WHMCS turns off both periods, and the timeline shows **Not renewable online** after the expiry date.

## 3. How clients renew and restore

While WHMCS still offers the renewal, the client sees a button with the price:

- **Renew at …** before the expiry date and during the stages the registry still renews.
- **Restore at …** during the redemption period. Renewing a co.za domain in redemption restores it at the registry. The redemption fee in WHMCS should cover the registry's restore charge.

The button opens the WHMCS domain renewal page, where the client pays the same amount.

Administrators see the prices but no button. A note under their timeline says the prices are what the client pays in WHMCS, and in which currency.

## Good to know

- **Premium domains** are shown without prices, because WHMCS prices their renewal from the registrar's quote. So are extensions without a renewal price in the client's currency.
- **Auto-renew invoices** use the domain's recurring amount, which can differ from the current renewal price the timeline shows.
- The timeline is left out for domains that are pending or transferred away.
- The view loads from the Gateway SRS API each time the page opens and waits at most 10 seconds. If the API can't be reached, the page shows without it.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| No timeline on the client's domain page | Check that the theme's `clientareadomaindetails.tpl` prints `{$hookOutput}`. Then check whether the admin domain tab shows a **Domain lifecycle** row. If it doesn't, the zone has no lifecycle at the registry, or the API couldn't be reached. Turn on **Debug** and look in **Utilities → Logs → Module Log**. |
| **Not renewable online** right after the expiry date | Set the extension's grace and redemption periods in WHMCS (step 2). |
| Stages show *Renew at the standard price* instead of an amount | The domain is premium, or the extension has no renewal price in the client's currency. Add the price in **Domain Pricing**. |
| The timeline's price differs from the renewal invoice | Auto-renew invoices use the domain's recurring amount. Update it on the client's **Domains** tab if it should follow your current price list. |
