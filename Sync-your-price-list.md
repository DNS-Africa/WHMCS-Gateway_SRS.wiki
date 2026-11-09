<!-- Generated from src/docs by scripts/build-wiki.py. Edit the source, not this page. -->

# Sync your price list

WHMCS can import your Gateway SRS cost prices and set your selling prices from them, so you don't have to type in prices for each extension by hand. This uses the WHMCS **Registrar TLD Sync** tool.

## What gets imported

The sync reads your **current Gateway SRS price list**, the same prices you're billed in the portal. For each extension it imports:

| WHMCS price | Gateway SRS product |
| --- | --- |
| Registration | `<tld>_new`, for example `africa_new` |
| Renewal | `<tld>_renew` |
| Transfer | `<tld>_transfer` |
| Redemption fee | `<tld>_redeem` |

It leaves out:

- **Premium, closed and special products.** Premium prices are looked up per name when a customer searches. See [Sell premium domains](Sell-premium-domains).
- **Extensions without a registration price.**

Other points:

- Every extension is imported with a **one-year** term. Set longer terms yourself under **Domain Pricing** if the registry allows them.
- The .za second-level domains (`co.za`, `net.za`, `org.za`, `web.za`) are imported without the EPP code requirement, because they don't use EPP codes for transfers.
- If the price list comes back incomplete, **nothing** is imported, rather than a partial list.

## What you need

- Gateway SRS activated and configured under **Configuration → System Settings → Domain Registrars**, with an API user that can read billing and pricing.
- **USD** set up as a currency under **Configuration → System Settings → Currencies**, with a current exchange rate if your default currency is different. Gateway SRS prices are in USD.

> [!IMPORTANT]
> The sync uses the environment set in **Account Mode**. A WHMCS connected to OTE imports **OTE** prices. Only sync prices for your live store from a WHMCS connected to your **Live** account.

## Run the sync

1. Go to **Utilities → Registrar TLD Sync**.
2. Choose **Gateway SRS**. WHMCS loads the price list and shows each extension with its cost and your current selling price.
3. Set your **margin** (a percentage or a fixed amount) and any rounding you want.
4. Tick the extensions to import. To add new extensions, tick them as well.
5. Click **Import**.
6. Go to **Configuration → System Settings → Domain Pricing** and check the imported prices. For each extension you sell through Gateway SRS, set **Auto Registration** to **Gateway SRS**.

Run the sync again whenever Gateway SRS publishes new prices, for example at a price-list change.

## Troubleshooting

| Error | What it means | What to do |
| --- | --- | --- |
| Gateway SRS returned an incomplete price list. No prices were imported. | The portal sent fewer prices than it said it would. | Try again in a few minutes. If it keeps happening, contact Gateway SRS support. |
| Gateway SRS returned invalid pricing data. | A price-list row was missing a price or currency. | Contact Gateway SRS support. Nothing was imported. |
| Gateway SRS returned mixed currencies for one extension. | One extension's prices weren't all in the same currency. | Contact Gateway SRS support. |
| An authentication or permission error | The portal user or JWT can't read the price list. | Check the credentials under **Domain Registrars → Gateway SRS**, and that the API user has billing and pricing permissions. |
| An extension you sell is missing | It has no standard registration price on your price list, or it's a premium or special product. | Ask Gateway SRS support whether it's on your price list. |

Turn on **Debug** in the registrar settings and check **Utilities → Logs → Module Log** for the request history.
