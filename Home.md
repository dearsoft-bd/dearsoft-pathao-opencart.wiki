# DearSoft Pathao for OpenCart

Pathao courier integration for OpenCart 3.x, by [DearSoft](https://dearsoft.com.bd).

## Install

1. Zip the contents of the `oc3/` folder (`install.xml` and `upload/`) as an `.ocmod.zip`.
2. Extensions > Installer: upload the zip.
3. Extensions > Modifications: click Refresh.
4. Extensions > Extensions > Shipping: install Pathao and click Edit.

## Configure

Enter your Pathao Client ID, Client Secret, username and password. Use sandbox mode while testing. Credentials stay in your own store settings.

## Orders

- Sales > Pathao Orders lists orders and their Pathao status.
- Send an order to Pathao from that page or the "Send to Pathao" shortcut. An order that already has a consignment cannot be sent twice.
- Auto-send is off by default. When on, it only triggers for orders in a processing or complete status.

## Notes

Independent integration, not affiliated with Pathao. Licensed GPL-3.0.
