[Yellow Pages Business Scraper](https://apify.com/ramman/yellow-pages-business-scraper?fpr=data)

# Yellow Pages Business Scraper - Lead Generation Tool

Transform your lead generation process with this powerful Yellow Pages scraper. Built specifically for Apify, this actor automatically extracts real business contact information from Yellow Pages directories, giving you access to thousands of potential leads in minutes.

## What This Tool Does

This Yellow Pages scraper is your secret weapon for building comprehensive business databases. Instead of manually searching through hundreds of Yellow Pages listings, this tool automatically:

- **Discovers businesses** by searching Yellow Pages with your keywords and location
- **Extracts contact details** including business names, phone numbers, addresses, and websites
- **Handles pagination** automatically, so you get results from multiple pages
- **Delivers clean data** in structured JSON format ready for your CRM or marketing tools

## Why Yellow Pages Scraping?

Yellow Pages remains one of the most comprehensive business directories available. While many businesses have moved online, Yellow Pages still contains:

- **Local business listings** that may not appear in Google searches
- **Verified contact information** including physical addresses and phone numbers
- **Business categories** that help you target specific industries
- **Geographic data** perfect for location-based marketing campaigns

### Built for Yellow Pages

Unlike generic scrapers, this tool is specifically optimized for Yellow Pages:

- **Custom selectors** that understand Yellow Pages structure
- **Pagination handling** that follows "next page" links automatically
- **URL generation** that creates proper search queries from your keywords
- **Anti-blocking measures** to ensure reliable data collection

## How to Use This Tool

Configure Your Search
Enter your search parameters:

- **Search Keyword**: What type of business you want (e.g., "restaurants", "plumbers", "lawyers")
- **Location**: Where to search (e.g., "New York NY", "Los Angeles CA", "10001")
- **Max Pages**: How many pages to scrape (default: 5, max: 200)
- **Extract Websites**: Whether to get business website URLs (Yes/No)
- **Include Source URL**: Whether to include Yellow Pages links (Yes/No)

## Input Parameters Explained

| Parameter | Description | Required | Default |
| --- | --- | --- | --- |
| `searchKeyword` | What type of business you're looking for (e.g., "plumbers", "lawyers", "restaurants") | Yes | "restaurants" |
| `location` | Where to search (city, state, or ZIP code) | Yes | "New York NY" |
| `maxPagesToScrape` | How many pages to process (more pages = more businesses) | No | 5 |
| `extractWebsites` | Whether to extract business website URLs | No | true |
| `includeSourceUrl` | Include original Yellow Pages links in output | No | false |

## What You'll Get

Each business listing includes comprehensive information:

```
{
  "businessName": "Joe's Pizza & Restaurant",
  "phone": "+1 (555) 123-4567",
  "address": "123 Main Street, New York, NY 10001",
  "website": "https://joespizza.com",
  "scrapedAt": "2024-01-15T10:30:00.000Z"
}
```

## Real-World Use Cases

### Sales Teams

Build prospect lists by scraping businesses in your target market. Get phone numbers and addresses for cold calling and direct mail campaigns.

### Marketing Agencies

Create comprehensive business databases for email marketing, social media campaigns, and market research.

### Business Development

Identify potential partners, competitors, and market opportunities in specific geographic areas.

### Market Research

Analyze business density, industry distribution, and market saturation in different locations.

## How It Works

The tool works in simple steps:

1. **Search**: Creates Yellow Pages search URLs from your keywords and location
2. **Extract**: Gets business data from each page
3. **Follow**: Automatically finds and follows next page links
4. **Format**: Cleans and formats the information
5. **Deliver**: Saves structured data ready for your use

**Ready to transform your lead generation?** This Yellow Pages scraper gives you access to thousands of business contacts in minutes, not hours. Deploy it today and start building your prospect database!

*Built specifically for Yellow Pages US business directory scraping with lead generation in mind.* 🎯📊