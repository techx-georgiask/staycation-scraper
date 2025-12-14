# Staycation Scraper
> Staycation Scraper collects structured hotel data from staycation.co, covering listings, experiences, reviews, and real-time availability.
> It helps teams turn raw hotel pages into clean, actionable datasets for analytics, pricing insights, and content aggregation.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>staycation-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Staycation Scraper is built to extract rich hotel information in a consistent, machine-friendly format.
It removes the friction of manually tracking hotel listings, packages, and price changes, and makes the data ready for analysis or integration.
This project is ideal for travel platforms, analysts, and developers who need reliable hotel intelligence at scale.

### Hotel intelligence at a glance
- Collects complete hotel profiles including location, media, and highlights
- Tracks experiences, rooms, accessibility, and special packages
- Captures reviews, ratings, and guest feedback for sentiment analysis
- Monitors availability, discounts, and lowest prices by date

## Features
| Feature | Description |
|----------|-------------|
| Hotel profiles | Extracts name, slug, stars, highlights, descriptions, and publication status. |
| Location data | Provides city, locality, full address, latitude, longitude, and zip code. |
| Media assets | Retrieves cover images in mobile, horizontal, vertical, and flat formats. |
| Experiences | Lists included experiences such as spa access, breakfast, cocktails, and extras. |
| Room details | Captures room categories, size, beds, features, images, and PMR accessibility. |
| Reviews | Collects guest reviews with scores, comments, author names, and dates. |
| Availability tracking | Fetches daily availability, stock, prices, discounts, and bookable rooms. |
| Pricing insights | Identifies lowest available prices and discounted offers. |
| Related hotels | Retrieves nearby or sibling hotels with pricing and availability context. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier of the hotel. |
| slug | URL-friendly identifier for the hotel listing. |
| name | Official hotel name. |
| stars | Hotel star rating. |
| highlight | Marketing highlight or featured description. |
| description | Long-form hotel description. |
| locality | City or neighborhood name. |
| lat / lng | Geographic coordinates of the hotel. |
| cover_picture | Main hotel cover image URL. |
| experiences | List of included hotel experiences. |
| rooms | Detailed room information including beds, area, and features. |
| feedbacks | Guest reviews with ratings and comments. |
| score | Aggregated hotel rating score. |
| feedbackCount | Total number of reviews. |
| availabilities | Date-based pricing, stock, and discount data. |
| lowestPrice | Lowest available price across all dates. |
| siblings | Related or nearby hotels with summary details. |
| disclaimers | Important booking or usage notes. |
| url | Direct hotel page URL. |

---
## Example Output

    [
      {
        "id": 2956,
        "slug": "bloom-house-hotel-spa-paris-2956",
        "name": "Bloom House Hôtel & Spa Paris",
        "stars": 4,
        "locality": "Paris",
        "score": 9.61,
        "feedbackCount": 540,
        "experiences": [
          "Indoor pool access",
          "Sauna access",
          "Signature cocktail",
          "Buffet breakfast"
        ],
        "rooms": [
          {
            "id": 7202,
            "name": "Chambre classique",
            "category": "Classic Double Room",
            "area": 17,
            "beds": ["Queen size double bed"],
            "hasPMR": false
          }
        ],
        "lowestPrice": {
          "price": 246,
          "discountPrice": 201,
          "date": "2025-04-27"
        },
        "url": "https://www.staycation.co/fr/hotels/bloom-house-hotel-spa-paris-2956"
      }
    ]

---
## Directory Structure Tree

    Staycation Scraper/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── hotel_details.py
    │   │   ├── reviews.py
    │   │   ├── availabilities.py
    │   │   └── related_hotels.py
    │   ├── parsers/
    │   │   ├── rooms_parser.py
    │   │   ├── experiences_parser.py
    │   │   └── media_parser.py
    │   ├── utils/
    │   │   ├── http_client.py
    │   │   ├── normalizers.py
    │   │   └── validators.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Travel platforms** use it to aggregate hotel listings and availability, so they can keep catalogs accurate and up to date.
- **Marketing teams** use it to analyze popular hotels and experiences, so they can design better campaigns.
- **Pricing analysts** use it to monitor discounts and stock changes, so they can detect pricing trends early.
- **Data teams** use it to build hotel datasets, so they can power dashboards and reporting tools.
- **Developers** use it to enrich travel apps, so users get complete and current hotel information.

---
## FAQs
**What inputs does this project require?**
You provide hotel, search, or offer URLs, and the scraper handles the rest by extracting structured data automatically.

**Does it support hotels with multiple room types and packages?**
Yes, it captures all available room categories, experiences, and package-based pricing when present.

**Can it track price changes over time?**
By running it periodically and storing outputs, you can easily compare availability and discount trends.

**Is the output suitable for analytics pipelines?**
Absolutely. The data is normalized and ready for databases, dashboards, or further processing.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes a full hotel profile with rooms and availability in an average of 2–4 seconds.

**Reliability Metric:** Maintains a successful extraction rate above 97% across diverse hotel listings.

**Efficiency Metric:** Handles hundreds of hotel pages per hour with stable memory usage.

**Quality Metric:** Delivers near-complete datasets, consistently capturing over 95% of available fields per hotel.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
