# Enquiries and shortlist: review of the live site and integration spec (v1.10, 2 Dec 2026)

Reviewed: sox1000/chooseyourvenue (EnquiryController, EnquiryService,
HomeController shortlist actions, Views/Enquiry, _RequestForProposal,
venue/room/offer/package views, wwwroot/js/custom.js).

Venue email addresses are not exposed on the site. The problems are abuse
(enquiries too easy to send in bulk) and enquiries that lose information.

## 1. Abuse: fix first

| # | Problem | Where | Fix |
|---|---|---|---|
| A1 | No captcha. `CaptchaSettings` is bound in config but never used. | EnquiryController POST /enquiry | Cloudflare Turnstile on every enquiry form; verify the token server-side before sending. |
| A2 | No server-side validation. `EnquiryDto` has no `[Required]`/`[EmailAddress]` and the controller never checks `ModelState`. An enquiry with no email or name is sent. | EnquiryDto, EnquiryController | Data annotations (name, email, event type, date, guests required; email format; brief max 4,000 chars) and `if (!ModelState.IsValid) return View(enquiry)`. |
| A3 | Shortlist has no cap and `/home/add-to-shortlist` has no antiforgery token. A script can add hundreds of venues, then one POST emails them all (each BCCs Ben and reviews). | HomeController.AddToShortlist | Cap at 10 venues; antiforgery on add/remove; only active, listed CompanyLocationIds accepted. |
| A4 | No rate limit. | POST /enquiry | ASP.NET rate limiter: 5 enquiries per IP per hour, 20 per email per day. |
| A5 | No honeypot. | Enquiry forms | Hidden `website` field; reject silently if filled. |
| A6 | Spam check is an exact email match only. | EnsureNotSpamAsync | Also block disposable email domains and links-only briefs; log rejected attempts. |
| A7 | `/enquiry/enquiryemailasync` has no antiforgery token. | EnquiryController | Add `[ValidateAntiForgeryToken]`. |

## 2. Enquiries that lose information or never send

| # | Problem | Fix |
|---|---|---|
| B1 | **Room enquiries arrive as venue enquiries.** Views/Enquiry/Index.cshtml posts `SingleEnquiryCompanyLocationId` but not `RoomId`, so `room` is always null and `ClientRoomEnquiryEmailTemplate` is never used. | Add `<input type="hidden" asp-for="RoomId" />`. |
| B2 | **Offer is never named.** UrlService adds `?enquiryTypeTex=offer&note=...` (typo, and nothing reads it), and the `.enquirevenue` click handler ignores the link's href. | Route `/enquiry/new/{id}?offer={OfferId}`; read it in `Index(int? companyLocationId, int? roomId, int? offer)`; post `OfferId`; name the offer in the venue email subject and body. JS should follow the link's own href. |
| B3 | **Packages have no enquiry button.** `_Packages.cshtml` shows packages with no action. | "Enquire about this package" → `/enquiry/new/{id}?package={PackageId}`, plus Save. Post `PackageId`; name it in the email. |
| B4 | **Request for Proposal tab sends to the whole shortlist.** `_RequestForProposal` does not post `SingleEnquiryCompanyLocationId`, so every venue in the session shortlist receives it. | Post `SingleEnquiryCompanyLocationId = Model.Venue.CompanyLocationId`. |
| B5 | RFP hidden field is named `Enquiry.IsRequestForProposal ` (trailing space), so it never binds and the AJAX call gets the full thank-you page. | Remove the space (name and id). |
| B6 | **Silent loss.** If the session shortlist is empty (30-minute idle timeout, app restart, second server), `SaveEnquiryAsync` returns without sending and the visitor still sees "Thank you". All exceptions are also swallowed and redirected to thanks. | A direct enquiry must not depend on the session: send to `SingleEnquiryCompanyLocationId` whether or not it is shortlisted. Return a result; show the thank-you page only when at least one venue was sent, otherwise redisplay the form with an error. |
| B7 | Sessions use `AddDistributedMemoryCache` (server memory). | Keep the shortlist in a signed cookie (ids only, max 10), and in the account when signed in. |
| B8 | Room cards link to `enquiry.html` (template leftover). | `/enquiry/new/{CompanyLocationId}/room/{RoomId}`. |
| B9 | Shortlist on room cards and room pages saves the venue, not the room; labels use `for="toggle-heart_1"`. | Save `{companyLocationId, roomId}`; fix label `for` to match the input id. |
| B10 | Single enquiries ignore the rest of the shortlist, with no choice offered. | Optional unticked "Also send to the {n} other venues in your shortlist". |

## 3. Where enquiry and shortlist appear (prototype)

| Page | Enquire | Save to shortlist |
|---|---|---|
| Venue detail `/venues/{venue}` | `/enquiry/new/{id}` | venue |
| Room `/venues/{venue}/room-hire/{room}/{id}` | `/enquiry/new/{id}/room/{roomId}` | room |
| Offer `/venue-offers/details/{id}/{seo}` and offer cards | `/enquiry/new/{id}?offer={offerId}` | offer |
| Packages (venue × occasion, venue detail) | `/enquiry/new/{id}?package={packageId}` | package |
| Venue × occasion `/venue/{venue}/{eventType}` | `/enquiry/new/{id}?occasion={eventType}` (pre-selects event type) | venue |
| Listing cards | (View venue) | venue |
| `/shortlist` | one enquiry to every saved item (max 10) | remove |

Prototype pages: `/enquiry/new/2245`, `/enquiry/new/2245/room/27076`,
`/enquiry/new/3112` (package), `/shortlist`, `/enquiry/thanks`. All noindex.

## 4. Venue email must say what was asked about

Subject: `New enquiry: {EventType}, {Guests} guests, {Date}` plus
` · Room: {RoomName}` / ` · Offer: {OfferTitle}` / ` · Package: {PackageName}`.
Same line at the top of the email body. Store RoomId, OfferId, PackageId and
AddedBy (page source) on the Enquiry row so reports can count enquiries per
room, offer and package.
