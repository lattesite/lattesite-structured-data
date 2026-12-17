# LatteSite Structured Data - Schema.org JSON-LD generation in Java

LatteSite Structured Data turns [Schema.org](https://schema.org/) structured data, written as plain Java objects,
into [JSON-LD](https://json-ld.org/) strings. You can embed these strings in a page's
`<script type="application/ld+json">` element so that search engines can show
[rich results](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data).

It is a standalone module of [LatteSite](https://github.com/corgrath/lattesite), an SEO
(Search Engine Optimization) focused, lightweight static site generator (SSG) framework in Java.
This module does not need the rest of LatteSite, so you can use it in any Java 17+ project.

## Official website

Please visit the official website for more details:

- https://www.lattesite.se

## Supported Schema.org types

- Articles: `Article`, `BlogPosting`, `TechArticle`
- Products: `Product`, `Review`, `PropertyValue`, `Brand`, `PeopleAudience`
- Offers: `Offer`, `MonetaryAmount`, `OfferShippingDetails`, `ShippingDeliveryTime`, `QuantitativeValue`, `MerchantReturnPolicy`
- Organizations: `Organization`, `OnlineStore`, `MedicalBusiness`, `MedicalClinic`, `SportsOrganization`
- People: `Person`, `ContactPoint`
- Pages: `WebSite`, `WebPage`, `AboutPage`, `ProfilePage`, `BreadcrumbList`
- FAQ: `FAQPage`, `Question`, `Answer`
- Creative works: `CreativeWork`, `SoftwareApplication`, `WebApplication`
- Places: `PostalAddress`, `Country`, `DefinedRegion`, `GeoCoordinates`
- Other: `Thing`, `Language`, `ImageObject`, `DonateAction`

## Example

```java
import lattesite.structureddata.schemas.breadcrumbs.StructuredDataBreadcrumb;
import lattesite.structureddata.schemas.breadcrumbs.StructuredDataBreadcrumbList;
import lattesite.structureddata.services.StructuredDataService;

StructuredDataBreadcrumbList breadcrumbs = new StructuredDataBreadcrumbList("https://www.example.com/products/#breadcrumbs");
breadcrumbs.getBreadcrumbs().add(new StructuredDataBreadcrumb("Home", "https://www.example.com/"));
breadcrumbs.getBreadcrumbs().add(new StructuredDataBreadcrumb("Products", "https://www.example.com/products/"));

StructuredDataService service = new StructuredDataService();
String json = service.toJSON(breadcrumbs);
```

Output:

```json
{
    "@context": "https://schema.org/",
    "@type": "BreadcrumbList",
    "@id": "https://www.example.com/products/#breadcrumbs",
    "itemListElement": [
        {
            "@type": "ListItem",
            "position": 1,
            "name": "Home",
            "item": "https://www.example.com/"
        },
        {
            "@type": "ListItem",
            "position": 2,
            "name": "Products",
            "item": "https://www.example.com/products/"
        }
    ]
}
```

`StructuredDataService` uses 4-space indentation and `\n` newlines by default. To change them, use
`new StructuredDataService(indentation, spacing, newline)`.

## Requirements

- Java 17 or later
- [LatteSite Commons](https://github.com/lattesite/lattesite-commons): its JAR (in `libs/lattesite/`) must be on the classpath

## Principles

- Lightweight, with no external frameworks
- POJO (Plain Old Java Objects): every Schema.org type is a plain Java class
- Object-Oriented Programming style
- Dependencies are passed in through constructors
- A single exported JAR (Java Archive) artifact

## Releases & Distribution

- New JAR artifact releases may be published at any time, so there are no defined milestones.
- Versions are named by [date of release](https://en.wikipedia.org/wiki/Software_versioning#Date_of_release),
  in the [ISO 8601 date format](https://en.wikipedia.org/wiki/ISO_8601), for example `lattesite-structured-data-2026-12-17.jar`
- Compiled JAR artifacts are available in the `/releases/` directory of this repository.
- `lattesite.structureddata.Version.VERSION` holds the release date of the JAR, for example `"2026-12-17"`.
- Each JAR includes the `.java` source files next to the compiled classes, so the code and its documentation can be
  read directly from the JAR.

## Development process

The project owner controls the development of the project, including adding/rejecting contributions.

There are no defined commit message conventions at this time.

## Project Information

- License - See LICENSE.md for details (Apache License 2.0)
- Notice - See NOTICE.md for attribution and legal notices
- Contributing - See CONTRIBUTING.md for guidelines
