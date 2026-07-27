## 🤖 [Goeshow Exhibitor List Scraper](https://apify.com/skython/goeshow-exhibitor-list-scraper)

Simple web scraper for extracting exhibitor data from trade show exhibitor lists provided by **Goeshow**. Easily scrape company profiles including **company details, websites, social media links, product categories, contact person, and more**. 

Ideal for **B2B lead generation, market research, event networking, and competitive analysis**. Supports multiple **Goeshow** exhibition websites with a consistent HTML structure.

> [Apify](https://apify.com/) is a cloud platform and marketplace for web scraping and automation tools.

---

## Contents

- [Features](#features)

- [Use Cases](#use-cases)

- [Supported Website Structure](#supported-website-structure)

- [Supported Goeshow Events (Exhibitor Lists)](#supported-goeshow-events-exhibitor-lists)

- [Testing Exhibitor List URLs](#testing-exhibitor-list-urls-for-free)

- [Exhibitor List Scraper - All-In-One Version](#exhibitor-list-scraper---all-in-one-version)

- [Data Fields](#data-fields)

- [Example Output](#example-output)

- [My Other Exhibitor List Scrapers](#my-other-exhibitor-list-scrapers)

---

## Features

- Scrape all exhibitor profiles from supported Goeshow event websites

- Extract detailed data from every exhibitor profile page

- Company primary information (address, website)

- Social media links (LinkedIn, Facebook, Instagram, Twitter)

- Contact person details

- Two output formats (Single-Row & Multi-Row)

- Multi-Row format for Excel-friendly product category filtering

- Export to JSON, CSV, and Excel

---

## Use Cases

- **B2B Lead Generation:** Build targeted contact lists for marketing and sales outreach. 

- **Market Research:** Analyze exhibitors by product categories, brands, and sectors.  

- **Event Networking:** Familiarize yourself with exhibitors before attending trade fairs.  

- **Competitive Analysis:** Track competitor participation and product focus areas.

---

## Supported Website Structure

- This scraper is designed to extract data from exhibitor directories with the same HTML structure as the supported Goeshow exhibitor lists below.

- Take a look at some of the event websites from the below list. Your event website URL might be in that list.

- If you are not sure about if this actor is capable of scraping your event URL, test it with [**Exhibitor List Scrapers URL Tester**](https://apify.com/skython/exhibitor-list-scrapers-router) actor.

---

## Supported Goeshow Events (Exhibitor Lists)

> The following partial list includes Goeshow exhibitor directory URLs that have been tested so far. Other Goeshow events or different events with the same website structure may also be supported.

> Some event URLs may have been updated or canceled entirely; please check them before using.

- [maps.goeshow.com/vg/annual/2026](https://maps.goeshow.com/vg/annual/2026/exhibitor_list)

- [maps.goeshow.com/vg/annual/2025](https://maps.goeshow.com/vg/annual/2025/exhibitor_list)

- [maps.goeshow.com/rims/annual/2026](https://maps.goeshow.com/rims/annual/2026/exhibitor_list)

- [maps.goeshow.com/rims/annual/2025](https://maps.goeshow.com/rims/annual/2025/exhibitor_list)

- [maps.goeshow.com/mdna/xpo/2026](https://maps.goeshow.com/mdna/xpo/2026/exhibitor_list)

- [maps.goeshow.com/mdna/xpo/2025](https://maps.goeshow.com/mdna/xpo/2025/exhibitor_list)

- [maps.goeshow.com/ausa/annual/2026](https://maps.goeshow.com/ausa/annual/2026/exhibitor_list)

- [maps.goeshow.com/ausa/annual/2025](https://maps.goeshow.com/ausa/annual/2025/exhibitor_list)

- [maps.goeshow.com/eaa/airventure/2026](https://maps.goeshow.com/eaa/airventure/2026/exhibitor_list)

- [maps.goeshow.com/eaa/airventure/2025](https://maps.goeshow.com/eaa/airventure/2025/exhibitor_list)

- [maps.goeshow.com/siia/nationalconference/2025](https://maps.goeshow.com/siia/nationalconference/2025/exhibitor_list)

- [maps.goeshow.com/aam/annual/2026](https://maps.goeshow.com/aam/annual/2026/exhibit_map)

- [maps.goeshow.com/aam/annual/2025](https://maps.goeshow.com/aam/annual/2025/exhibit_map)

- [maps.goeshow.com/rcma/annual/2026](https://maps.goeshow.com/rcma/annual/2026/exhibit_map1)

- [meetings.ausa.org/annual/2026](https://meetings.ausa.org/annual/2026/multi_floorplan.cfm)

- [portal.annualmeeting.aam-us.org/2026](https://portal.annualmeeting.aam-us.org/2026/exhibit_map.cfm)

- [s4.goeshow.com/rcma/annual/2026](https://s4.goeshow.com/rcma/annual/2026/exhibit_map1.cfm)

- [maps.goeshow.com/afp/annual/2026](https://maps.goeshow.com/afp/annual/2026/exhibitor_list)

- [maps.goeshow.com/maps/global/2026](https://maps.goeshow.com/maps/global/2026/exhibitor_list)

- [maps.goeshow.com/maps/global/2025](https://maps.goeshow.com/maps/global/2025/exhibitor_list)

- [meetings.ausa.org/annual/2025](https://meetings.ausa.org/annual/2025/multi_floorplan.cfm)

- [s7.goeshow.com/maps/global/2026](https://s7.goeshow.com/maps/global/2026/exhibit_map.cfm)

---

## Testing Exhibitor List URLs for FREE

- Since I have multiple exhibitor list scraper actors for different types of trade event websites, it might be hard to find the correct actor for your exhibitor list URL.

- Use [**Exhibitor List Scrapers URL Tester**](https://apify.com/skython/exhibitor-list-scrapers-router) actor to test your exhibitor list URLs **for FREE** and see which scraper can process them.

---

## Exhibitor List Scraper - All-In-One Version

- I also provide an **All-In-One** version that combines **my 30+ exhibitor list scrapers** into a single actor.

- Instead of searching for the correct scraper for each event URL, simply provide the event URL and the actor automatically selects the appropriate scraper.

- ➡️ [Exhibitor List Scraper - All-In-One](https://apify.com/skython/exhibitor-list-scraper)

---

## Data Fields

<table>
  <thead>
    <tr>
    <th><span style="font-size:14px;">Company</span></th>
    <th><span style="font-size:14px;">Social</span></th>
    <th><span style="font-size:14px;">Additional</span></th>
    </tr>
  </thead>
    <tbody>
        <tr>
            <td>Profile URL</td>
            <td>LinkedIn</td>
            <td>Hall Stands</td>
        </tr>
        <tr>
            <td>Company Name</td>
            <td>Facebook</td>
            <td>Product Categories</td>
        </tr>
        <tr>
            <td>Address</td>
            <td>Instagram</td>
            <td>Contact Persons</td>
        </tr>
        <tr>
            <td>Website</td>
            <td>Twitter / X</td>
            <td></td>
        </tr>
    </tbody>
</table>

---

## Example Output

```json
{
  "___exhibitor_profile_url": "https://maps.goeshow.com/vg/annual/2026/exhibitor/025FC989-DA32-4219-8A26-00DBDDC0680E",
  "__company_name": "IDEXX",
  "_company_address": "Westbrook, ME, 04092, United States",
  "_company_country": "United States",
  "_company_website": "https://www.idexx.com",
  "_hall_stands": "521",
  "_social_url_linkedin": "https:/linkedin.com/company/idexx",
  "_social_url_facebook": "https:/facebook.com/idexx",
  "_social_url_instagram": "https:/instagram.com/idexx",
  "contact_persons": [
    {
      "name": "Jackie Terranova"
    }
  ],
  "product_categories": [
    "Diagnostic Test Kits",
    "Preventative Care for Cats and Dogs",
    "Reference Laboratories",
    "Telemedicine, Specialty Clinician, & Referral Consultants",
    "Ultrasonography - Equipment, Supplies, & Training",
    "X-Ray Equipment"
  ]
}
```

---

## My Other Exhibitor List Scrapers

- [Exhibitor List Scraper - All-In-One](https://apify.com/skython/exhibitor-list-scraper)

- [Koelnmesse Exhibitor List Scraper](https://apify.com/skython/koelnmesse-exhibitor-list-scraper)

- [Messe Frankfurt Exhibitor List Scraper](https://apify.com/skython/messe-frankfurt-exhibitor-list-scraper)

- [Map Your Show Exhibitor List Scraper](https://apify.com/skython/map-your-show-exhibitor-list-scraper)

- [Messe Düsseldorf Exhibitor List Scraper](https://apify.com/skython/messe-duesseldorf-exhibitor-list-scraper)

- [Xporience Exhibitor List Scraper](https://apify.com/skython/xporience-exhibitor-list-scraper)

- [Reed Expo Exhibitor List Scraper](https://apify.com/skython/reed-expo-exhibitor-list-scraper)

- [Messe München Exhibitor List Scraper](https://apify.com/skython/messe-muenchen-exhibitor-list-scraper)

- [Xporience Exhibitor List Scraper V2](https://apify.com/skython/xporience-exhibitor-list-scraper-2)

- [Nürnberg Messe Exhibitor List Scraper](https://apify.com/skython/nuernberg-messe-exhibitor-list-scraper)

- [GSMA MWC Exhibitor List Scraper](https://apify.com/skython/gsma-mwc-exhibitor-list-scraper)

- [Messe Berlin Exhibitor List Scraper](https://apify.com/skython/messe-berlin-exhibitor-list-scraper)

- [AFAG Messe Exhibitor List Scraper](https://apify.com/skython/afag-messe-exhibitor-list-scraper)

- [Messe Stuttgart Exhibitor List Scraper](https://apify.com/skython/messe-stuttgart-exhibitor-list-scraper)

- [Messe Essen Exhibitor List Scraper](https://apify.com/skython/messe-essen-exhibitor-list-scraper)

- [Informa Markets Exhibitor List Scraper](https://apify.com/skython/informa-markets-exhibitor-list-scraper)

- [Informa Markets Exhibitor List Scraper V2](https://apify.com/skython/informa-markets-exhibitor-list-scraper-2)

- [Ungerboeck Exhibitor List Scraper](https://apify.com/skython/ungerboeck-exhibitor-list-scraper)

- [A2Z Events Exhibitor List Scraper](https://apify.com/skython/a2z-events-exhibitor-list-scraper)

- [Deutsche Messe Exhibitor List Scraper](https://apify.com/skython/deutsche-messe-exhibitor-list-scraper)

- [Newfront Exhibitor List Scraper](https://apify.com/skython/newfront-exhibitor-list-scraper)

- [EasyFairs Exhibitor List Scraper](https://apify.com/skython/easyfairs-exhibitor-list-scraper)

- [IEG Expo Exhibitor List Scraper](https://apify.com/skython/ieg-expo-exhibitor-list-scraper)

- [The Smarter E Exhibitor List Scraper](https://apify.com/skython/the-smarter-e-exhibitor-list-scraper)

- [Schall Messen Exhibitor List Scraper](https://apify.com/skython/schall-messen-exhibitor-list-scraper)

- [Messe München Exhibitor List Scraper V2](https://apify.com/skython/messe-muenchen-exhibitor-list-scraper-2)

- [Comexposium Exhibitor List Scraper](https://apify.com/skython/comexposium-exhibitor-list-scraper)

- [IME Events Exhibitor List Scraper](https://apify.com/skython/ime-events-exhibitor-list-scraper)

- [ANDMORE Exhibitor List Scraper](https://apify.com/skython/andmore-exhibitor-list-scraper)

- [Comexposium Exhibitor List Scraper V2](https://apify.com/skython/comexposium-exhibitor-list-scraper-2)

- [Informa Markets Exhibitor List Scraper V3](https://apify.com/skython/informa-markets-exhibitor-list-scraper-3)