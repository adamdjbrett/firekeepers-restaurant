# FIREKEEPERS RESTAURANT

[![Deploy to xmit](https://github.com/adamdjbrett/firekeepers-restaurant/actions/workflows/xmit-deploy.yml/badge.svg?branch=main)](https://github.com/adamdjbrett/firekeepers-restaurant/actions/workflows/xmit-deploy.yml)

Built with JAMSTACK 11ty developed by Adam Dj Brett

---

## HELP And WORK

Need help or have project want work with me ??

Contact Me
+ https://adamdjbrett.com
+ info@adamdjbrett.com

---

### How to

#### For User with Backend CMS
+ You can deploy backend cms on netlify we use decap cms.
+ For first you need to login and setup your site access on your cms.
+ Setup your site on metadata configuration
+ Update Home page on Home
+ Update Static page on pages collections
+ Setup your breakfast page on Breakfast setup
+ Update your breakfast menu on Breakfast Data
+ Setup your Menu's page on Menu Page setup
+ Update your item menu on Menu Data
+ Update contact page on Contact page
+ Update 404 page on 404 page

#### For Developer Code Base Structures : 
+ Setup your site on `_data/metadata.yaml`
+ Update Home page on `content/index.md`
+ Create a Static page on `content/page/*.md`
+ Setup Breakfast page on `content/menu/breakfast.md`
+ Add Breakfast menu on `_data/breakfast.yaml` - you can use options, variant , and list for your breakfast menu.
+ Setup Menu's page on `content/menu/menu.md`.
+ Add New Menu on `_data/menus.yaml`  - you can use options for item menu.
+ Update 404 page on `content/404.md`
+ You can also show or hide section for breakfast , menu , contact, reservation on your configuration page.
+ This project is including auto SEO injection scripts.

---

## HELP And PROJECTS

Need help or have project want work with me ??

Contact Me
+ https://adamdjbrett.com
+ info@adamdjbrett.com

## CHANGELOG 


- 20260114cc
- metadata.yaml : hours updated, added facebook url, commented out twitter and instagram

- 20260115cc
- working on lorem ispum blurbs
- blurbs found : 7 total
- researched similar sites for study   
- home : index.md : header, welcome, about (short intro), all blurbs updated
- about : about.md : informative about blurb updated
- recieved updated menus heic files
- recieved git instructions
- menu : menu.md blurb updated
- breakfast : breakfast.md blurb updated
- contact : contact.md blurb updated

- 20260116cc
- breakfast.yaml : menu updated
- breakfast.yaml : item 'for the kiddies' does not exist in new menu : commented out
- BUG NOTICE: firekeepers.info breaks structure!! does not populate with information from other pages, then sublinks under itself and not the main structure, many of the page section headings link to it! 
- menus.yaml : menu prices and additional text updated
- seo.njk : added <!-- JSON-LD Schema SEO --> structured data

- 20260116cc
- fulfilling requested changes
- add instagram https://instagram.com/firekeepersrestaruant done
- error, instagram account not functional
- using likely instagram link https://www.instagram.com/firekeepersrestaurant/
- add links to google maps done
- disable reservations done

Thanks to [xmit.co](https://xmit.co) for hosting.
