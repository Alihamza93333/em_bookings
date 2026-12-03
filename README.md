#EM Bookings and EM Bookings Pro
EM Bookings is a WordPress appointment scheduling plugin for small businesses and service providers. It gives customers a booking page and portal, and gives administrators tools to manage appointments, services, staff and availability. EM Bookings Pro adds group bookings, recurring appointments, event registration, staff tools and optional integrations.

Ali Hamza developed this project for the bachelor's thesis Empirical Study of Software Component Lifecycle at Vilnius University Šiauliai Academy. The thesis uses LatePoint and LatePoint Pro as comparison products.
Plugins
Plugin	Version	Features
EM Bookings	2.0.3	Solo appointments, customer portal, administrator calendar, holidays and day-off scheduling, booking management and settings protection
EM Bookings Pro	1.0.1	Group bookings and events with seat limits, weekly and monthly appointment series, a staff dashboard, coupons, packages, invoice and payment integrations, reminders and booking webhooks


Pro requires an active copy of EM Bookings 2.0.3 or later and declares PHP 7.4 or later. The base plugin can run on its own.
Installation
1. Install the two folders, em-bookings and em-bookings-pro, under wp-content/plugins/. To install from the WordPress dashboard, upload a separate ZIP for each plugin under Plugins → Add New → Upload Plugin.
2. Activate EM Bookings first. Then activate EM Bookings Pro if you need the add-on features.
3. In the EM Bookings admin menu, configure services, staff, locations and working hours.
4. Publish a booking page with [juma_booking] and a customer portal page with [juma_customer_portal]. Select the portal page in the plugin settings.
Pro setup
- Booking types and payments. Open EM Bookings → Settings → Booking & Integrations to configure services as solo appointments, groups or events. Set seat limits for group and event services. Pro supports Stripe and PayPal checkout, with invoices in EUR and optional deposits. Recurring appointments can be grouped into one checkout for the series.
- Staff access. Assign the EM Booking Staff role to a dedicated WordPress account and link it to a staff profile under EM Bookings → Settings → Staff Accounts. Staff use their WordPress dashboard to manage assigned appointments and edit their profile.
- Reminders and webhooks. Configure WordPress email or Twilio for SMS and WhatsApp as needed. Background tasks use WordPress Cron.
- Calendar subscription. Customers can copy a private calendar subscription URL from the portal. The feed is one-way. Booking changes and cancellations are made through EM Bookings.
Verification status
- Original EM Bookings: Stripe card payments and invoice generation were tested in Stripe's sandbox during the internship.
- EM Bookings Pro: Non-payment workflows were exercised on the internship demo site with v1.0.0. The v1.0.1 release addressed issues found during testing.
- Pro payment verification: Stripe and PayPal checkout remain unverified in Pro. Before enabling either gateway on a live site, verify the booking, payment and invoice flow in that provider's sandbox.
Keep WordPress credentials, payment keys, Twilio tokens, private calendar URLs and customer data out of the repository.
License
The base plugin declares GPL v2 or later in its plugin header. EM Bookings Pro 1.0.1 has no separate license declaration in its plugin header or bundled readme.
