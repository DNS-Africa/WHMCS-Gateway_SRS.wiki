<!-- Generated from src/docs by scripts/build-wiki.py. Edit the source, not this page. -->

# Gateway SRS for WHMCS: help and how-tos

Step-by-step guides for setting up and running the Gateway SRS registrar module in WHMCS. For installation, authentication and a reference of every feature, see the [module guide](https://github.com/DNS-Africa/WHMCS-Gateway_SRS#readme).

## How-tos

| Guide | Use it when |
| --- | --- |
| [Enable the Gateway SRS Manager addon](Enable-the-Gateway-SRS-Manager-addon) | You want the balance, DNSSEC, token status and one-click update pages, or an administrator can't open the manager. |
| [Sell premium domains](Sell-premium-domains) | You want to sell premium names, or a premium registration fails with a charge or premium-price error. |
| [Set low-balance alerts](Set-low-balance-alerts) | You want an email before your Gateway SRS credit runs out. |
| [Sync your price list](Sync-your-price-list) | You want WHMCS to import Gateway SRS costs and set your selling prices. |

## Before you ask for help

1. Check which module version you run. It's shown in **Addons → Gateway SRS Manager**, and in the registrar settings under **Configuration → System Settings → Domain Registrars → Gateway SRS**.
2. Turn on **Debug** in the registrar settings, repeat the action, and look in **Utilities → Logs → Module Log**. Passwords, tokens and contact details are never logged.
3. Try the same action on a WHMCS connected to your Gateway SRS **OTE** account before you change anything on live.

Still stuck? Email [support@gatewaysrs.com](mailto:support@gatewaysrs.com) with the module version, the domain name, and the exact error text.
