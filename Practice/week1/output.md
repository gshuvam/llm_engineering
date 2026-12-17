# Website Architecture & Content Report

## 1. Executive Summary
- **Website Purpose:** Tiny‑Sites.com is a B2B web‑design agency that delivers affordable, high‑quality, custom‑built websites for local businesses, emphasizing quick delivery, full ownership, and no hidden monthly fees.
- **Target Audience:** Small‑to‑medium‑sized local businesses seeking an online presence, digital agencies looking for collaborators, and entrepreneurs who want a fully‑owned website without ongoing cost.
- **Core Functional Areas:**  
  1. Landing / Home page – overview & value proposition.  
  2. About – company background, mission, FAQ.  
  3. Services – three core offerings: Custom Design, Maintenance, Mobile & SEO solutions.  
  4. Contact – enquiry form & contact details.  
- **Metrics Summary:** 4 Pages Analyzed | 1 Primary Hub (Home) | 3 Primary Category Pages | 0 Orphaned Pages

## 2. Visual Site Map
```mermaid
flowchart TD
    node_root["/ (Home Page – Affordable Web Design)"] --> node_about["/about/ (About – Company Overview)"]
    node_root --> node_services["/services/ (Services – Solution Catalog)"]
    node_root --> node_contact["/contact/ (Contact – Enquiry Form)"]

    subgraph MainSection["Main Site Sections"]
        node_root
        node_about
        node_services
        node_contact
    end
```

## 3. Directory & Page-by-Page Content Inventory
| Page URL / Key | Page Title / Role | Section / Category | Content Summary | Incoming Links | Outgoing Links |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/` | Home – Landing Page | Root | Highlights Affordable Web Design for Local Businesses, emphasizes quick 2‑4 week turnaround, full ownership, and customizable services. | 3 (About, Services, Contact) | 4 (self, About, Services, Contact) |
| `https://tiny-sites.com/about/` | About – Company Information | About | Detailed history, mission, values, FAQ covering quick turn‑around, ongoing costs, hosting options, and client testimonials. | 3 (Home, Services, Contact) | 4 (self, Home, Services, Contact) |
| `https://tiny-sites.com/services/` | Services – Solution Catalog | Services | Describes three main services: Custom Website Design, Ongoing Maintenance, Responsive Mobile Design, plus SEO, training, and ‘More’ link back to services. | 3 (Home, About, Contact) | 4 (self, Home, About, Contact) |
| `https://tiny-sites.com/contact/` | Contact – Contact Form | Contact | Encourages visitors to submit enquiries via form (Name, Phone, Email, Enquiry, Message, etc.) and provides email, phone contact options. | 3 (Home, About, Services) | 4 (self, Home, About, Services) |
| `Footer` | Footer – Shared Footer Component | Footer (non‑page object) | © 2026 Tiny Sites; Designed by Tiny Sites. | N/A | N/A |

> **Notes:**  
> - All pages subscribe to the same navigation structure, ensuring mutual visibility.  
> - No page exists without an incoming or outgoing link.

## 4. Information Architecture & Flow Analysis
### Primary User Journeys
- **Discovery Journey:**  
  `Home` ➜ `Services` ➜ `Contact` – Visitors learn about the service offering, move to detailed catalog, then request a quote via the contact form.  
- **Company‑Information Journey:**  
  `Home` ➜ `About` ➜ `Services` – Users looking for company credibility and background navigate from launch page to about, then explore services.

### Structural Anomalies & Issues
- **Orphaned Pages:** None detected.  
- **Dead-End Pages:** None detected – each page contains the primary navigation encouraging onward movement.  
- **Missing / Unresolved Targets:** No broken internal links; all href targets exist in the dictionary.