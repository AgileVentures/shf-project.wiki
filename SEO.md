# SEO for the website  

_Put info about SEO concepts, goals, and work here_

## SEO information and concepts

https://moz.com/beginners-guide-to-seo/basics-of-search-engine-friendly-design-and-development

## Misc. and Open questions


## Technical work to be implemented

- basic meta tags structure and implementation for pages
   - use [`meta-tags`](https://github.com/kpumuk/meta-tags) gem and add relevant meta tag information to pages
- Structured data: schema.org tags for individual companies, events, etc - to provide better info that is displayed by search engines
   - https://developers.google.com/search/docs/guides/intro-structured-data

- XML sitemap 
   - updated... when? [when a company page is updated?  what kicks it off?  Observer Pattern?
   - how? Sitemap gem: https://github.com/kjvarga/sitemap_generator  will generate it automatically (we can use a rake task + cron to set the frequency, and/or when someone adds a new company to re-generate the new page(s).  
   - Maybe admin can export it and upload it every now and then? No need to be a system responsibility. And it only lists the pages to crawl, NOT content. 


### References:

https://moz.com/beginners-guide-to-seo/basics-of-search-engine-friendly-design-and-development

---

## Search rankings



### 2019-02-18

SEO rank in google.se

keywords:
hund, hundägare, hundinstruktör, hundentreprenör, Sveriges Hundföretagare, svenskt hundföretag, etisk, H-märkt, hundkurs

keyword searches BEFORE we put in meta-tags:


**hund**

   not in top 100


**hundägare**

   Rank: 29

   Att vara hundägare - Sveriges Hundföretagare

   https://sverigeshundforetagare.se/agare/att-vara-hundagare/


**hundinstruktör**

   Rank: 54

   Hundinstruktör - Sveriges Hundföretagare
https://sverigeshundforetagare.se/medlemskriterier/instruktor/
   Hundinstruktör. För att kunna ansöka om medlemskap som Instruktör i Sveriges    Hundföretagare behöver du: Slutfört, med godkänt resultat, en grundläggande ...


**hundentreprenör**

_Rank: 8_

Emma Willblads videoblogg - Sveriges Hundföretagare
https://sverigeshundforetagare.se/emma-willblads-videoblogg/

Emma Willblads videoblogg. Emma Willblad är hundentreprenör ut i fingerspetsarna, klok, kunnig och rolig. För att ta del av Emmas videoblogg, klicka här!


_Rank: 9_

Kunskapsbank Hundägare - Sveriges Hundföretagare
https://sverigeshundforetagare.se/kunskapsbank-hundagare/

Emma Willblads videoblogg. Emma Willblad är hundentreprenör ut i fingerspetsarna, klok, kunnig och rolig. För att ta del av Emmas videoblogg, klicka här!
Sidnavigering



**Sveriges Hundföretagare**

Rank: 1
Sveriges Hundföretagare – KOMPETENS – GLÄDJE – OMTANKE
https://sverigeshundforetagare.se/

En branschorganisation grundad år 1983. Sveriges Hundföretagare enar hundföretagare med etiskt hundtänk, och hög kvalitet på sina tjänster och med modern ...



**svenskt hundföretag**

Rank: 1

Sveriges Hundföretagare – KOMPETENS – GLÄDJE – OMTANKE

https://sverigeshundforetagare.se/

En branschorganisation grundad år 1983. Sveriges Hundföretagare enar hundföretagare med etiskt hundtänk, och hög kvalitet på sina tjänster och med modern ...



**hundkurs**

not in top 100


**H-märkt**

_Rank: 1_

Bli H-märkt - Sveriges Hundföretagare
https://sverigeshundforetagare.se/foretag/bli-h-markt/
H-märket! Sveriges Hundföretagares officiella kvalitetsmärkning av hundtjänster. H-märket är till för att hjälpa konsumenter av hundtjänster att veta vem de ...

_Rank: 2_

Medlemmar i Sveriges Hundföretagare

https://hitta.sverigeshundforetagare.se/
Hitta H-märkt företag. Nedan listas anslutna företag. Sök efter företag genom att använda sökfunktionen. Dölj Sökfunktionen. Kategori. Canineopat, Civila ...


