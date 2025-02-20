Here's the complete process flow:

Order Creation
Shopify order received via API (ShopifyService)
QR code generated with order details (QRCodeGenerator)
QR code printed for package (PrintService)
Order synced to Odoo (OdooService)
Inventory updated in Odoo
Package Preparation
Staff prepares items
QR code attached to package
Package marked ready (PackageService)
Status updated in Odoo
Dispatch Process
Staff scans QR code (QRCodeScanner)
System validates order data (DispatchService)
Updates Odoo status
Records dispatch time
Updates inventory
QR Code Management
Processed QR codes moved to archive
Maintains audit trail
Enables order tracking